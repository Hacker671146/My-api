const axios = require('axios');

// --- CONFIGURATION ---
const API_URL = "https://draw.ar-lottery01.com/WinGo/WinGo_30S/GetHistoryIssuePage.json?ts=";
const ENGINE_NAME = "PRITESH AI ENGINE v4.0 JS";

class PriteshHistoryTracker {
    constructor() {
        this.total_bets = 0;
        this.wins = 0;
        this.losses = 0;
        this.accuracy = 0;
        this.last_prediction = null;
        this.target_issue = null;
        this.history_records = [];
        this.last_processed_issue = null;
    }

    // API se data lane ka function
    async fetch_data() {
        try {
            const ts = Date.now();
            const response = await axios.get(`${API_URL}${ts}`, { timeout: 5000 });
            return response.data?.data?.list || [];
        } catch (e) {
            return null;
        }
    }

    // Prediction Logic (Avg of last 5)
    ai_logic(data) {
        const last_nums = data.slice(0, 5).map(x => parseInt(x.number));
        const avg = last_nums.reduce((a, b) => a + b, 0) / last_nums.length;
        return avg < 4.6 ? "BIG" : "SMALL";
    }

    // Dashboard UI
    update_dashboard(next_issue, next_pred) {
        process.stdout.write('\x1Bc'); // Screen Clear
        console.log("============================================================");
        console.log(`                🚀 ${ENGINE_NAME} 🚀                `);
        console.log("============================================================");
        console.log(` TOTAL: ${this.total_bets} | WINS: ${this.wins} | LOSS: ${this.losses} | ACCURACY: ${this.accuracy.toFixed(2)}%`);
        console.log("============================================================");
        console.log(` ${'ISSUE'.padEnd(12)} | ${'RESULT'.padEnd(8)} | ${'PREDICT'.padEnd(8)} | STATUS`);
        console.log("------------------------------------------------------------");

        // Sirf last 10 records dikhayega (Latest upar)
        const history = [...this.history_records].slice(-10).reverse();
        history.forEach(rec => {
            console.log(` ${String(rec.issue).padEnd(12)} | ${rec.res.padEnd(8)} | ${rec.pred.padEnd(8)} | ${rec.stat}`);
        });

        console.log("============================================================");
        console.log(` >> NEXT TARGET: ${next_issue} | PREDICTION: ${next_pred} <<`);
        console.log("============================================================");
    }

    async start() {
        console.log("Engine Start Ho Raha Hai...");
        
        while (true) {
            const data = await this.fetch_data();
            
            if (!data || data.length === 0) {
                await new Promise(r => setTimeout(r, 2000));
                continue;
            }

            const latest = data[0];
            const curr_issue = parseInt(latest.issueNumber);
            const curr_num = parseInt(latest.number);
            const curr_res = curr_num <= 4 ? "SMALL" : "BIG";

            // 1. Result Check (Purane target ko check karo)
            if (this.target_issue === curr_issue) {
                const isWin = (this.last_prediction === curr_res);
                const status = isWin ? "✅ WIN" : "❌ LOSS";
                
                this.total_bets++;
                if (isWin) this.wins++; else this.losses++;
                this.accuracy = (this.wins / this.total_bets) * 100;

                this.history_records.push({
                    issue: curr_issue,
                    res: `${curr_num}(${curr_res[0]})`,
                    pred: this.last_prediction,
                    stat: status
                });
                this.target_issue = null;
            }

            // 2. New Prediction (Naye issue ke liye)
            if (curr_issue !== this.last_processed_issue) {
                const prediction = this.ai_logic(data);
                this.last_prediction = prediction;
                this.target_issue = curr_issue + 1;
                
                this.update_dashboard(this.target_issue, prediction);
                this.last_processed_issue = curr_issue;
            }

            // 2 second wait (API spam se bachne ke liye)
            await new Promise(r => setTimeout(r, 2000));
        }
    }
}

// Chalao!
new PriteshHistoryTracker().start();
