import requests
import time
import os
from datetime import datetime

# --- SETTINGS ---
API_URL = "https://draw.ar-lottery01.com/WinGo/WinGo_30S/GetHistoryIssuePage.json?ts="
ENGINE_NAME = "PRITESH AI ENGINE v4.0"

class PriteshHistoryTracker:
    def __init__(self):
        self.total_bets = 0
        self.wins = 0
        self.losses = 0
        self.accuracy = 0.0
        self.last_prediction = None
        self.target_issue = None
        # History list to store last 10 results
        self.history_records = [] 

    def fetch_data(self):
        try:
            ts = int(time.time() * 1000)
            r = requests.get(f"{API_URL}{ts}", timeout=5)
            return r.json().get('data', {}).get('list', [])
        except:
            return None

    def ai_logic(self, data):
        # AI Logic: Analyzing recent trends
        last_nums = [int(x['number']) for x in data[:5]]
        avg = sum(last_nums) / len(last_nums)
        # Prediction based on probability shift
        return "BIG" if avg < 4.6 else "SMALL"

    def update_dashboard(self, current_issue, actual_num, actual_res, next_issue, next_pred):
        os.system('cls' if os.name == 'nt' else 'clear')
        
        print(f"━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━")
        print(f"                🚀 {ENGINE_NAME} 🚀                ")
        print(f"━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━")
        print(f" TOTAL: {self.total_bets} | WINS: {self.wins} | LOSS: {self.losses} | ACCURACY: {self.accuracy:.2f}%")
        print(f"━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━")
        
        # --- LAST 10 HISTORY TABLE ---
        print(f" {'ISSUE':<12} | {'RESULT':<8} | {'PREDICT':<8} | {'STATUS':<6}")
        print(f" ----------------------------------------------------------")
        
        # Display only last 10 records
        for rec in self.history_records[-10:][::-1]: # Reverse to show latest on top
            print(f" {rec['issue']:<12} | {rec['res']:<8} | {rec['pred']:<8} | {rec['stat']}")
            
        print(f" ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━")
        print(f" >> NEXT TARGET: {next_issue} | PREDICTION: {next_pred} <<")
        print(f" ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━")

    def start(self):
        last_processed_issue = None
        
        while True:
            data = self.fetch_data()
            if not data:
                continue

            latest = data[0]
            curr_issue = int(latest['issueNumber'])
            curr_num = int(latest['number'])
            curr_res = "SMALL" if curr_num <= 4 else "BIG"

            # 1. Check if the result for our target issue is now out
            if self.target_issue == curr_issue:
                status = "✅ WIN" if self.last_prediction == curr_res else "❌ LOSS"
                
                # Update Stats
                self.total_bets += 1
                if "WIN" in status: self.wins += 1
                else: self.losses += 1
                self.accuracy = (self.wins / self.total_bets) * 100
                
                # Add to History List
                self.history_records.append({
                    "issue": curr_issue,
                    "res": f"{curr_num}({curr_res[0]})",
                    "pred": self.last_prediction,
                    "stat": status
                })
                self.target_issue = None

            # 2. If new issue detected, generate next prediction
            if curr_issue != last_processed_issue:
                prediction = self.ai_logic(data)
                self.last_prediction = prediction
                self.target_issue = curr_issue + 1
                
                self.update_dashboard(curr_issue, curr_num, curr_res, self.target_issue, prediction)
                last_processed_issue = curr_issue

            time.sleep(2)

if __name__ == "__main__":
    PriteshHistoryTracker().start()
