# 🌜 LLM Wrapper: Work Choices & Design Documentation

## 1️⃣ Introduction

### **Objective**

The goal of this project is to develop a wrapper that intelligently selects the appropriate **Large Language Model (LLM) API** based on the nature of the input prompt. Instead of directly calling a specific API, the wrapper dynamically determines whether to route the request to **Gemini 1.5 Flash** or **Meta Llama 3.3 70B Instruct Turbo Free**, ensuring optimized performance and response quality.

### **Why a Wrapper-Based Approach?**

A wrapper provides a **centralized interface** for API selection, making it easier to manage multiple LLMs while improving efficiency and reliability. This approach ensures:

- **Automated API selection** based on the prompt type.
- **Flexibility** to integrate additional LLMs in the future.
- **Failure handling and retries** for improved robustness.

---

## 2️⃣ Work Choices: Why This Approach?

### **Explored Approaches**

Several strategies were considered for deciding which API to call, each with its own trade-offs:

| Approach                                                         | Pros                                  | Cons                                   | Final Decision |
| ---------------------------------------------------------------- | ------------------------------------- | -------------------------------------- | -------------- |
| **Manual API Selection** (User chooses API per request)          | Simple to implement                   | Not scalable, user-dependent           | ❌ Rejected     |
| **Static API Assignment** (Fixed API for each query type)        | No extra processing                   | Rigid, cannot adapt to diverse prompts | ❌ Rejected     |
| **Weighted API Selection** (Dynamically assigns weights to APIs) | Adapts over time                      | Requires tracking and tuning           | ❌ Rejected     |
| **Reinforcement Learning-Based API Selection**                   | Improves over time, self-learning     | High compute cost, complex training    | ❌ Rejected     |
| **Rule-Based Prompt Classification (Final Approach)**            | Fast, deterministic, minimal overhead | Needs well-defined rules               | ✅ Chosen       |

### **Why Rule-Based Classification?**

- **Lightweight & Efficient** – No need for ML training or tracking user feedback.
- **Explainable & Deterministic** – Predictable routing logic without unexpected decisions.
- **Scalable** – New APIs can be added with minimal modifications.

---

## 3️⃣ System Design: How the Wrapper Works

### **Architecture Overview**

The wrapper follows a **rule-based classification** system that analyzes the prompt and determines the best API. The system is structured as follows:

1️⃣ **User submits a prompt** via the wrapper.
2️⃣ **Prompt is classified** based on its content:

- If it's a **factual or textual** query → **Gemini 1.5 Flash** is selected.
- If it's a **logical or mathematical** problem → **Meta Llama 3.3 70B** is used.
3️⃣ **The selected API is called**, and the response is returned.
4️⃣ **Failure Handling**: If an API fails, retry logic is applied before returning an error message.

## 4️⃣ Why These APIs Were Chosen?

Several LLMs were evaluated before selecting Gemini and Llama 3.3. The key considerations included performance, cost, and domain expertise.

| API                    | Strengths                                | Weaknesses             | Final Choice?               |
| ---------------------- | ---------------------------------------- | ---------------------- | --------------------------- |
| **Gemini 1.5 Flash**   | Strong in factual/textual queries        | Weak in reasoning/math | ✅ Yes (for factual/textual) |
| **Meta Llama 3.3 70B** | Excellent logical/mathematical reasoning | Higher latency         | ✅ Yes (for logical/math)    |
| **GPT-4 Turbo**        | Best accuracy                            | Expensive              | ❌ No (costly)               |
| **Claude 3**           | Good at summarization                    | Limited reasoning      | ❌ No (not suitable)         |

The **combination of Gemini and Llama 3.3** was selected to balance speed, accuracy, and cost.

---

## Current Interface & Future Expansion
At present, the LLM wrapper operates as a CLI-based interface, allowing users to submit prompts via the command line. However, if required, a Flask-based web interface can be developed to provide a more user-friendly experience. This would allow seamless interaction through a web application, making it easier to integrate with other systems or services.