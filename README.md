# study-plan-concierge-agent
AI-powered multi-agent study plan generator using Gemini 2.5 Flash and Kaggle Agents Intensive.
# 🎓 Smart StudyPlan Concierge Agent  
### Multi-Agent AI System | Google × Kaggle Agents Intensive | Gemini 2.5 Flash

This project is my Capstone submission for the **5-Day AI Agents Intensive** hosted by Google and Kaggle.

It implements a **fully automated, multi-agent concierge system** designed to:
- Generate personalized study plans  
- Recommend learning resources  
- Track progress  
- Adapt plans dynamically  
- Produce visual charts  
- Export all results automatically  

---

## 🚀 Features

### ✔ Multi-Agent Architecture
1. **Assessment Agent**  
   Extracts JSON profile from natural language.

2. **Study Plan Agent**  
   Generates a day-wise markdown study plan.

3. **Resource Recommendation Agent**  
   Adds YouTube, Kaggle, and book references.

4. **Progress Tracker Agent**  
   Updates the plan based on user feedback.

5. **Chart Generator**  
   Creates:
   - hours_per_topic.png  
   - priority_distribution.png  

---

## 🧠 Core Technologies
- **Gemini 2.5 Flash**
- `google-genai v1.48.0`
- Kaggle Notebook
- Python 3.11
- Matplotlib (for charts)

---

---

## 🖥️ How to Use

1. Open the notebook:  
   `notebook.ipynb`  
2. Set `GEMINI_API_KEY` in environment  
3. Run the pipeline:

```python
result = run_auto_full(
    user_description="I want to learn DSA in 45 days...",
    progress_feedback="I missed day 3..."
)


