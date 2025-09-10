# CrowdWisdomTrading - CrewAI X Creator Search (Intern assignment)

## Summary
Searches X (Twitter) creators posting about US financial markets, filters creators with followers >= 5000 and >=5 posts in last 14 days, and writes JSON output with stats.

## Files
- crewai_x_user_search.py
- requirements.txt
- sample_output.json (example)
- submit_email.txt (suggested email to Gilad)

## Setup
1. Create venv and install:
   python -m venv venv
   source venv/bin/activate   # Windows: venv\\Scripts\\activate
   pip install -r requirements.txt

2. Demo run (no external deps):
   python crewai_x_user_search.py --mode demo --out sample_output.json

3. snscrape run (no X API token):
   pip install snscrape
   python crewai_x_user_search.py --mode snscrape --keywords "US stocks,earnings" --out results.json

4. X API run (if you have a bearer token):
   pip install tweepy
   python crewai_x_user_search.py --mode xapi --bearer YOUR_BEARER_TOKEN --keywords_file keywords.txt --out results.json
