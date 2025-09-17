# Betting-Live-Luswata
High-value betting dashboard with live odds and alerts
import streamlit as st
import requests
import pandas as pd
import numpy as np
import plotly.graph_objects as go
import os
import smtplib
from email.mime.text import MIMEText
from datetime import datetime

# ======================
# API & Notification Keys
# ======================
API_KEY_ODDS = os.getenv("API_KEY_ODDS")
API_KEY_FOOTBALL = os.getenv("API_KEY_FOOTBALL")
RAPIDAPI_HOST = "api-football-v1.p.rapidapi.com"

TELEGRAM_BOT_TOKEN = os.getenv("TELEGRAM_BOT_TOKEN")
TELEGRAM_CHAT_ID = os.getenv("TELEGRAM_CHAT_ID")

EMAIL_ADDRESS = os.getenv("EMAIL_ADDRESS")
EMAIL_PASSWORD = os.getenv("EMAIL_PASSWORD")
EMAIL_RECIPIENT = os.getenv("EMAIL_RECIPIENT")

SPORT = "soccer_epl"
REGION = "uk"
MARKET = "h2h"
LEAGUE_ID = 39
SEASON = 2025

DAILY_LOG_FILE = "daily_value_bets.csv"

# ======================
# Notification Functions
# ======================
def send_telegram_message(message):
    if not TELEGRAM_BOT_TOKEN or not TELEGRAM_CHAT_ID:
        return
    url = f"https://api.telegram.org/bot{TELEGRAM_BOT_TOKEN}/sendMessage"
    payload = {"chat_id": TELEGRAM_CHAT_ID, "text": message}
    try:
        requests.post(url, data=payload)
    except:
        pass

def send_email(subject, body):
    if not EMAIL_ADDRESS or not EMAIL_PASSWORD or not EMAIL_RECIPIENT:
        return
    msg = MIMEText(body)
    msg['Subject'] = subject
    msg['From'] = EMAIL_ADDRESS
    msg['To'] = EMAIL_RECIPIENT
    try:
        with smtplib.SMTP_SSL('smtp.gmail.com', 465) as server:
            server.login(EMAIL_ADDRESS, EMAIL_PASSWORD)
            server.send_message(msg)
    except Exception as e:
        print("Email send failed:", e)

# ======================
# Football Functions
# ======================
def get_team_id_map():
    url = f"https://api-football-v1.p.rapidapi.com/v3/teams?league={LEAGUE_ID}&season={SEASON}"
    headers = {"X-RapidAPI-Key": API_KEY_FOOTBALL, "X-RapidAPI-Host": RAPIDAPI_HOST}
    response = requests.get(url, headers=headers)
    team_map = {}
    for t in response.json().get("response", []):
        team_map[t['team']['name']] = t['team']['id']
    return team_map

def get_recent_matches(team_id, last_n=5):
    url = "https://api-football-v1.p.rapidapi.com/v3/fixtures"
    headers = {"X-RapidAPI-Key": API_KEY_FOOTBALL, "X-RapidAPI-Host": RAPIDAPI_HOST}
    params = {"team": team_id, "last": last_n}
    response = requests.get(url, headers=headers, params=params)
    return response.json().get("response", [])

def calculate_form_multipliers(matches, team_name):
    if not matches: return 1.0, 1.0
    goals_scored, goals_conceded = 0,0
    for m in matches:
        home = m['teams']['home']['name']
        away = m['teams']['away']['name']
        score = m['score']['fulltime']
        if home == team_name:
            goals_scored += score['home']
            goals_conceded += score['away']
        elif away == team_name:
            goals_scored += score['away']
            goals_conceded += score['home']
    n = len(matches)
    attack_mult = (goals_scored / n)/1.5
    defense_mult = (goals_conceded / n)/1.0
    return attack_mult, defense_mult

def get_league_average_ratings():
    url = f"https://api-football-v1.p.rapidapi.com/v3/teams?league={LEAGUE_ID}&season={SEASON}"
    headers = {"X-RapidAPI-Key": API_KEY_FOOTBALL, "X-RapidAPI-Host": RAPIDAPI_HOST}
    response = requests.get(url, headers=headers)
    teams = response.json().get("response", [])
    attack_sum, defense_sum, count = 0,0,0
    for t in teams:
        tid = t['team']['id']
        matches = get_recent_matches(tid, last_n=10)
        if not matches: continue
        goals_scored, goals_conceded = 0,0
        for m in matches:
            score = m['score']['fulltime']
            goals_scored += score['home'] + score['away']
            goals_conceded += score['away'] + score['home']
        n = len(matches)
        attack_sum += (goals_scored/n)
        defense_sum += (goals_conceded/n)
        count +=1
    avg_attack = attack_sum/count if count else 1.5
    avg_defense = defense_sum/count if count else 1.0
    return avg_attack, avg_defense

def poisson_prob(lmbda, goals):
    return (np.exp(-lmbda)*(lmbda**goals))/np.math.factorial(goals)

def get_fair_odds(home_attack, away_attack, home_defense, away_defense, max_goals=6):
    lambda_home = home_attack*away_defense
    lambda_away = away_attack*home_defense
    prob_home, prob_draw, prob_away = 0,0,0
    for i in range(max_goals+1):
        for j in range(max_goals+1):
            p = poisson_prob(lambda_home,i)*poisson_prob(lambda_away,j)
            if i>j: prob_home+=p
            elif i==j: prob_draw+=p
            else: prob_away+=p
    return {"home_win_prob":prob_home,"draw_prob":prob_draw,"away_win_prob":prob_away,
            "fair_home":1/prob_home,"fair_draw":1/prob_draw,"fair_away":1/prob_away,
            "lambda_home":lambda_home,"lambda_away":lambda_away}

def get_live_odds():
    url = f"https://api.the-odds-api.com/v4/sports/{SPORT}/odds/?apiKey={API_KEY_ODDS}&regions={REGION}&markets={MARKET}"
    response = requests.get(url)
    if response.status_code!=200: st.error("Error fetching odds"); return pd.DataFrame()
    data = response.json()
    matches=[]
    for g in data:
        home=g['home_team']; away=g['away_team']
        for b in g['bookmakers']:
            for m in b['markets']:
                for o in m['outcomes']:
                    matches.append({'match':f"{home} vs {away}", 'home':home, 'away':away,
                                    'bookmaker':b['title'],'team':o['name'],'odds':o['price']})
    return pd.DataFrame(matches)

# ======================
# Streamlit App Setup
# ======================
st.set_page_config(page_title="Autonomous Betting Dashboard", layout="wide")
st.title("⚽ Autonomous Betting Dashboard with High-Value Bets")

# Load base ratings
try:
    df_csv = pd.read_csv("team_strengths.csv")
except:
    st.warning("CSV not found. Using defaults.")
    df_csv = pd.DataFrame({"team":["Arsenal","Liverpool"],"attack":[1.8,2.0],"defense":[0.9,0.8]})

team_ratings={}
for _,row in df_csv.iterrows():
    team=row['team']
    atk=st.sidebar.slider(f"{team} Attack",0.5,3.0,float(row["attack"]),0.1,key=f"{team}_atk")
    dfn=st.sidebar.slider(f"{team} Defense",0.5,1.5,float(row["defense"]),0.1,key=f"{team}_dfn")
    team_ratings[team]={"attack":atk,"defense":dfn}

# High-value bet threshold
value_threshold = st.sidebar.slider("Minimum Value Edge (%)",0,50,10)

# Daily summary hour
summary_hour = st.sidebar.slider("Daily Summary Hour",0,23,23)
SUMMARY_HOUR = summary_hour
SUMMARY_MINUTE = 0

# Daily log CSV
if not os.path.exists(DAILY_LOG_FILE):
    pd.DataFrame(columns=["timestamp","match","value_bets"]).to_csv(DAILY_LOG_FILE,index=False)

st.experimental_autorefresh(interval=120*1000,key="refresh_counter")

# Fetch odds & team map
df_odds = get_live_odds()
team_map = get_team_id_map()
league_avg_attack, league_avg_defense = get_league_average_ratings()

# Assign base ratings to unknown teams
for team in df_odds['home'].unique().tolist() + df_odds['away'].unique().tolist():
    if team not in team_ratings:
        team_ratings[team] = {"attack":league_avg_attack, "defense":league_avg_defense}

# Session state for trends
if 'trends' not in st.session_state:
    st.session_state.trends = {}

# ======================
# Dashboard Loop
# ======================
if not df_odds.empty:
    st.subheader("📊 Live Matches")
    for match in df_odds['match'].unique():
        st.markdown(f"### {match}")
        match_data = df_odds[df_odds['match']==match]
        home = match_data['home'].iloc[0]; away = match_data['away'].iloc[0]

        home_base=team_ratings[home]; away_base=team_ratings[away]
        home_form=calculate_form_multipliers(get_recent_matches(team_map.get(home,0)),home)
        away_form=calculate_form_multipliers(get_recent_matches(team_map.get(away,0)),away)

        home_attack=home_base['attack']*home_form[0]
        home_defense=home_base['defense']*home_form[1]
        away_attack=away_base['attack']*away_form[0]
        away_defense=away_base['defense']*away_form[1]

        fair=get_fair_odds(home_attack,away_attack,home_defense,away_defense)

        # Store trends
        match_key = f"{home}_vs_{away}"
        if match_key not in st.session_state.trends:
            st.session_state.trends[match_key] = {"timestamps":[],"home_prob":[],"draw_prob":[],"away_prob":[],"home_goals":[],"away_goals":[]}
        st.session_state.trends[match_key]["timestamps"].append(pd.Timestamp.now())
        st.session_state.trends[match_key]["home_prob"].append(fair['home_win_prob'])
        st.session_state.trends[match_key]["draw_prob"].append(fair['draw_prob'])
        st.session_state.trends[match_key]["away_prob"].append(fair['away_win_prob'])
        st.session_state.trends[match_key]["home_goals"].append(fair['lambda_home'])
        st.session_state.trends[match_key]["away_goals"].append(fair['lambda_away'])

        # Probability Trend
        fig_prob = go.Figure()
        fig_prob.add_trace(go.Scatter(x=st.session_state.trends[match_key]["timestamps"],
                                      y=st.session_state.trends[match_key]["home_prob"],
                                      mode='lines+markers', name=home, line=dict(color='green')))
        fig_prob.add_trace(go.Scatter(x=st.session_state.trends[match_key]["timestamps"],
                                      y=st.session_state.trends[match_key]["draw_prob"],
                                      mode='lines+markers', name="Draw", line=dict(color='gray')))
        fig_prob.add_trace(go.Scatter(x=st.session_state.trends[match_key]["timestamps"],
                                      y=st.session_state.trends[match_key]["away_prob'],
                                      mode='lines+markers', name=away, line=dict(color='red')))
        fig_prob.update_layout(title="Win Probability Trend", yaxis_title="Probability", xaxis_title="Time")
        st.plotly_chart(fig_prob, use_container_width=True)

        # Expected Goals Trend
        fig_goals = go.Figure()
        fig_goals.add_trace(go.Scatter(x=st.session_state.trends[match_key]["timestamps"],
                                       y=st.session_state.trends[match_key]["home_goals"],
                                       mode='lines+markers', name=home, line=dict(color='blue')))
        fig_goals.add_trace(go.Scatter(x=st.session_state.trends[match_key]["timestamps'],
                                       y=st.session_state.trends[match_key]["away_goals'],
                                       mode='lines+markers', name=away, line=dict(color='orange')))
        fig_goals.update_layout(title="Expected Goals Trend", yaxis_title="Goals", xaxis_title="Time")
        st.plotly_chart(fig_goals, use_container_width=True)

        # Bookmaker Odds & High-Value Bets
        st.write("Bookmaker Odds:")
        st.dataframe(match_data[['bookmaker','team','odds']])

        value_bets=[]
        for idx,row in match_data.iterrows():
            if row['team']==home:
                edge = (row['odds'] - fair['fair_home']) / fair['fair_home'] * 100
                if edge >= value_threshold:
                    value_bets.append(f"{row['team']} @ {row['odds']:.2f} (Fair: {fair['fair_home']:.2f}, Edge: {edge:.1f}%)")
            elif row['team']==away:
                edge = (row['odds'] - fair['fair_away']) / fair['fair_away'] * 100
                if edge >= value_threshold:
                    value_bets.append(f"{row['team']} @ {row['odds']:.2f} (Fair: {fair['fair_away']:.2f}, Edge: {edge:.1f}%)")

        if value_bets:
            msg = f"🔥 High-Value Bets for {match}:\n" + "\n".join(value_bets)
            st.success(msg)
            send_telegram_message(msg)
            send_email(f"High-Value Bets Alert: {match}", msg)

            # Log daily value bets
            timestamp = pd.Timestamp.now()
            df_log = pd.read_csv(DAILY_LOG_FILE)
            df_log = pd.concat([df_log, pd.DataFrame([{"timestamp": timestamp,"match":match,"value_bets":"\n".join(value_bets)}])], ignore_index=True)
            df_log.to_csv(DAILY_LOG_FILE,index=False)
        else:
            st.info("No high-value bets detected for this match.")

# ======================
# Daily Summary Check
# ======================
now = datetime.now()
if now.hour == SUMMARY_HOUR and now.minute == SUMMARY_MINUTE:
    df_log = pd.read_csv(DAILY_LOG_FILE)
    if not df_log.empty:
        summary_msg = "📅 Daily High-Value Bets Summary:\n"
        for idx,row in df_log.iterrows():
            summary_msg += f"\n{row['timestamp']} - {row['match']}:\n{row['value_bets']}\n"
        send_telegram_message(summary_msg)
        send_email("Daily High-Value Bets Summary", summary_msg)
        pd.DataFrame(columns=["timestamp","match","value_bets"]).to_csv(DAILY_LOG_FILE,index=False)
