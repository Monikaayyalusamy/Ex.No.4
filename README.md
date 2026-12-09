# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE:   02.12.2026                                                                         
### REGISTR NUMBER : 212224240094
## Aim: 
To write theprompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). 
* Zero-shot Prompting
* Few-shot Prompting
* Chain of Thought
* Persona Pattern
* Reverse Prompting
* Graph Prompting
* Active Prompting 

## Procedure:

### 1. Define the Scenario and Use Case:

### Scenario:

Agriculture plays an important role in food production, but farmers face challenges such as unpredictable weather, water scarcity, crop diseases, and soil quality problems. An AI-powered smart agriculture system can help farmers monitor crop conditions, analyse soil information, detect plant diseases, and improve irrigation management. The system uses IoT sensors, machine learning algorithms, and automated irrigation technologies to support better agricultural decisions.

### Target Audience:

Farmers, agricultural researchers, agricultural technology companies, and farming communities who want to improve crop productivity using modern technologies.

### Main Objectives:

- Improve crop productivity through intelligent monitoring.
- Reduce water wastage using automated irrigation.
- Detect crop diseases at an early stage.
- Monitor soil moisture and environmental conditions.
- Provide useful recommendations to farmers for better crop management.

### 2. Identify Prompt Patterns for Each Design Aspect:

### Idea Generation Prompts:

Comparative Analysis Prompt:

Definition: Asking for a comparison between two or more concepts by identifying their similarities and differences.

- "Compare traditional farming and smart farming techniques."
- "What are the differences between drip irrigation and sprinkler irrigation?"

Experiential Perspective Prompt:

- "As an agricultural scientist, explain the benefits of using AI in crop monitoring."
- "From a farmer's perspective, describe the challenges of using automated irrigation systems."

Everyday Functioning Prompts:

- "Explain how weather forecasting helps farmers plan agricultural activities."
- "Describe how soil moisture sensors help in daily farming."

Universal Prompt Structures:

- "Explain [agricultural concept] in simple terms with an example."
-"Describe the working process of [agricultural technology] step by step."

Prompt Size Limitations:

- "Analyse a 5000-word agricultural research report and summarize its findings."

 -Manageable chunks: "Analyse the first 1000 words and summarize the important findings, then continue with the remaining sections."

- "List 50 machine learning applications in agriculture."

 -Adjust for size: "Provide 10 machine learning applications at a time."



---

## Implementation of Advanced Prompt Engineering Techniques:

### 1. Zero-Shot Prompting:

**Description:**

Zero-Shot Prompting is a technique in which an AI model is given a task without providing any examples. The model generates an output based on its existing knowledge.

**Case Study: AI-Powered Smart Agriculture System**

**Prompt:**

Design an AI-powered smart agriculture system that uses IoT sensors and machine learning to monitor soil conditions, detect crop diseases, automate irrigation, and improve agricultural productivity.

**Output:**

An AI-powered smart agriculture system can be developed using the following components:

1.IoT Sensors – Measure soil moisture, temperature, and humidity.
2.Soil Monitoring System – Analyse soil conditions and identify nutrient requirements.
3.Machine Learning Model – Analyse agricultural data and predict possible crop problems.
4.Disease Detection System – Identify plant diseases using images of crop leaves.
5.Automated Irrigation System – Supply water based on soil moisture levels.
6.Weather Monitoring System – Collect weather information to support farming decisions.

The system continuously collects information from agricultural sensors and analyses the data using machine learning techniques. It helps farmers identify crop problems, manage water resources, and make better decisions to improve agricultural productivity.

**Evaluation:**

| Metric      | Observation |
| ----------- | ----------- |
| Reasoning   | Moderate    |
| Correctness | High        |
| Token Usage | Low         |

**Advantages:**
- Requires no prior examples.
- Generates quick responses.
- Suitable for basic engineering tasks.

**Limitations:**
- May provide general solutions.
- Does not include detailed implementation instructions.
- Output depends on the clarity of the prompt.

**Conclusion:**

Zero-Shot Prompting is useful for generating initial ideas and basic solutions for AI-powered smart agriculture applications.

---

### 2. Few-Shot Prompting:

**Description:**

Few-Shot Prompting is a technique in which the AI model is provided with a few examples before solving a new task. It helps the model understand the expected input and output pattern.

**Case Study: Crop Condition Monitoring**

**Prompt:**

Consider the following examples of agricultural conditions and their corresponding recommendations.

Example 1:

Input: Soil moisture level is very low.

Output: Recommend activating the irrigation system to provide sufficient water to the crops.

Example 2:

Input: Yellow spots are identified on crop leaves.

Output: Recommend inspecting the plants for possible nutrient deficiencies or diseases.

Example 3:

Input: High temperature is detected in the agricultural field.

Output: Recommend monitoring crop water requirements and checking soil moisture conditions.

Now solve:

Input: Soil temperature is higher than the recommended level.

Determine the appropriate agricultural recommendation.

**Output:**

The system should monitor the soil temperature and analyse its effect on crop growth. It should notify the farmer about the unusual temperature condition and recommend suitable measures such as maintaining proper soil moisture, using organic mulch, and monitoring the crop regularly.

**Evaluation:**

| Metric      | Observation |
| ----------- | ----------- |
| Reasoning   | High        |
| Correctness | High        |
| Token Usage | Medium      |

**Advantages:**
- Improves response consistency.
- Follows the pattern of given examples.
- Suitable for equipment monitoring and classification.

**Limitations:**
- Requires relevant examples.
- Incorrect examples may affect output quality.
- Uses more tokens than zero-shot prompting.

**Conclusion:**

Few-Shot Prompting helps generate consistent agricultural recommendations by learning from previously provided examples.

---

### 3. Chain of Thought Prompting:

**Description:**

Chain of Thought Prompting encourages the AI model to explain a problem-solving process through a sequence of logical steps. It is useful for breaking complex agricultural problems into smaller tasks.


**Case Study: Crop Disease Detection**

**Prompt:**

Explain the steps involved in using an AI-powered crop disease detection system to identify plant diseases and recommend suitable actions to farmers.

**Output:**

Step 1: Image Collection

Collect images of crop leaves using a mobile phone or agricultural camera.

Step 2: Image Processing

Process the collected images to improve their quality and prepare them for analysis.

Step 3: Disease Identification

Use a trained machine learning or deep learning model to identify possible disease patterns in the leaves.

Step 4: Disease Classification

Classify the detected condition into suitable categories based on the model's training data.

Step 5: Result Generation

Generate the disease identification result and display it to the farmer.

Step 6: Recommendation

Provide general guidance about possible treatment and preventive measures. Serious cases should be verified by an agricultural expert.

Step 7: Continuous Monitoring

Monitor the crops regularly to identify further changes and evaluate crop health.

**Evaluation:**

| Metric      | Observation |
| ----------- | ----------- |
| Reasoning   | Very High   |
| Correctness | High        |
| Token Usage | High        |

**Advantages:**
- Provides an organized problem-solving approach.
- Breaks complex tasks into smaller steps.
- Improves understanding of engineering processes.

**Limitations:**
- Generates lengthy responses.
- Requires more tokens.
- Generated steps need technical verification.

**Conclusion:**

Chain of Thought Prompting is useful for understanding complex agricultural processes through structured problem-solving steps.

---

### 4. Persona Pattern:

**Description:**

Persona Pattern is a technique in which the AI model is assigned a specific professional role. It generates responses based on the responsibilities and knowledge associated with that role.


**Case Study: Smart Agriculture Management**

**Prompt:**

Act as an Agricultural Technology Specialist. Recommend suitable technologies and improvements for a smart agriculture system that aims to improve crop productivity, reduce water wastage, detect crop diseases, and monitor soil conditions.

**Output:**

As an Agricultural Technology Specialist, I recommend the following improvements:

1.IoT Sensor Integration – Install sensors to monitor soil moisture, temperature, and humidity.
2.AI-Based Disease Detection – Use image recognition technology to identify possible crop diseases.
3.Automated Irrigation – Integrate smart irrigation systems to provide water according to soil moisture conditions.
4.Weather Monitoring – Use weather data to support agricultural planning.
5.Soil Analysis – Monitor soil properties and identify nutrient requirements.
6.Mobile Application – Develop a dashboard that allows farmers to view crop conditions and receive notifications.

These technologies can help farmers improve agricultural management, reduce unnecessary resource consumption, and make informed decisions about crop production.

**Evaluation:**

| Metric      | Observation |
| ----------- | ----------- |
| Reasoning   | High        |
| Correctness | High        |
| Token Usage | Medium      |

**Advantages:**
- Provides domain-specific suggestions.
- Produces professional responses.
- Improves relevance to the selected engineering field.

**Limitations:**
- Depends on the clarity of the assigned role.
- May generate general recommendations.
- Does not guarantee expert-level accuracy.

**Conclusion:**

Persona Pattern helps generate professional and domain-oriented recommendations by assigning a specific agricultural role to the AI model.

---

### 5. Reverse Prompting:

**Description:**

Reverse Prompting is a technique in which the user provides a desired result or output, and the AI model generates a suitable prompt that can be used to achieve that result.


**Case Study: AI-Based Smart Irrigation System**

**Desired Output:**

A smart irrigation system that automatically supplies water to crops based on soil moisture conditions, reduces water wastage, and allows farmers to monitor irrigation activities remotely.

**Prompt:**

Generate an effective prompt that can be used to design an AI-powered smart irrigation system capable of achieving the above objectives.

**Output:**

**Generated Prompt:**

"Design an AI-powered smart irrigation system that integrates IoT soil moisture sensors, automated water pumps, and a machine learning model. The system should continuously monitor soil moisture conditions, identify when crops require water, automatically control irrigation, and reduce unnecessary water consumption. Explain the main components, working process, and benefits of the system."

**Evaluation:**

| Metric      | Observation      |
| ----------- | ---------------- |
| Reasoning   | High             |
| Correctness | Moderate to High |
| Token Usage | Medium           |

**Advantages:**
- Helps generate prompts from expected results.
- Saves time in prompt creation.
- Useful when the desired output is already known.

**Limitations:**
- Generated prompts may need modifications.
- Depends on the clarity of the expected result.
- Does not guarantee the final system performance.

**Conclusion:**

Reverse Prompting helps create effective instructions by working backward from the expected smart irrigation system outcome.

---

### 6. Graph Prompting:

**Description:**

Graph Prompting is a technique in which information is represented through nodes and connections. It helps explain the relationships between different components of a system.

**Case Study: AI-Powered Smart Agriculture System**

**Prompt:**

Represent an AI-powered smart agriculture system as a graph showing the relationships between soil sensors, IoT controllers, cloud platforms, machine learning systems, crop disease detection, and automated irrigation.

**Output:**

The smart agriculture system can be represented using the following graph structure:

| Node                  | Connected Node          | Description                         |
| --------------------- | ----------------------- | ----------------------------------- |
| Soil Sensors           | IoT Controller     | Collect soil moisture and temperature data      |
| IoT Controller   | Data Gateway            | Transfer collected sensor information      |
| Data Gateway          | Cloud Platform          | Send agricultural data for storage        |
| Cloud Platform        | Machine Learning System        | Analyse agricultural information         |
| Machine Learning System      | Disease Detection System      | Identify possible crop diseases |
| rrigation Controller    | Water Pump         | Control water supply     |
| Disease Detection System        | Farmer Dashboard| Display possible disease alerts           |

**Graph Representation:**

```text
       Soil Sensors
               |
               v
         IoT Controller
               |
               v
          Data Gateway
               |
               v
          Cloud Platform
               |
               v
    Machine Learning System
          /          \
         v            v
 Disease Detection  Irrigation
     System         Controller
         |              |
         v              v
 Farmer Dashboard   Water Pump
```

The graph illustrates how information moves between different agricultural components to support crop monitoring, disease detection, and automated irrigation.


**Evaluation:**

| Metric      | Observation |
| ----------- | ----------- |
| Reasoning   | High        |
| Correctness | High        |
| Token Usage | Medium      |

**Advantages:**
- Represents system relationships clearly.
- Improves understanding of component connections.
- Helps visualize complex engineering systems.
- Supports organized information presentation.

**Limitations:**
- Large graphs may become difficult to understand.
- Requires correct relationship identification.
- Does not automatically perform system optimization.

**Conclusion:**

Graph Prompting is effective for representing the connections between different components of an AI-powered smart agriculture system.

---

### 7. Active Prompting:

**Description:**

Active Prompting is a technique in which the AI model identifies missing information and asks the user for additional details before generating a suitable response.

**Case Study: Smart Crop Management**

**Prompt:**

Suggest an AI-based crop management strategy for a farmer who wants to improve crop productivity, reduce water usage, and identify possible crop diseases.

**Output:**

Before recommending a suitable crop management strategy, please provide the following information:

1.Crop Type – Which crop is being cultivated, such as rice, wheat, or tomato?
2.Land Area – What is the total area of the agricultural land?
3.Soil Type – Is the soil sandy, clayey, or loamy?
4.Water Availability – What is the main source of irrigation?
5.Weather Conditions – What are the usual temperature and rainfall conditions?
6.Crop Health – Are there any visible signs of disease or pest attacks?

After receiving these details, an appropriate crop management strategy can be suggested based on the farming requirements.


**Evaluation:**

| Metric      | Observation    |
| ----------- | -------------- |
| Reasoning   | Very High      |
| Correctness | High           |
| Token Usage | Medium to High |

**Advantages:**
- Identifies missing information.
- Reduces unnecessary assumptions.
- Produces more relevant recommendations.
- Supports requirement-based decision-making.

**Limitations:**
- Requires additional user interaction.
- Takes more time to obtain the final output.
- May increase token consumption.

**Conclusion:**

Active Prompting improves the relevance of agricultural recommendations by collecting the required information before generating solutions.

---

## Comparison of Prompting Techniques:

The seven prompting techniques are compared based on reasoning, correctness, and token usage.

| Prompting Technique      | Reasoning | Correctness      | Token Usage    |
| ------------------------ | --------- | ---------------- | -------------- |
| Zero-Shot Prompting      | Moderate  | High             | Low            |
| Few-Shot Prompting       | High      | High             | Medium         |
| Chain of Thought         | Very High | High             | High           |
| Persona Pattern          | High      | High             | Medium         |
| Reverse Prompting        | High      | Moderate to High | Medium         |
| Graph Prompting          | High      | High             | Medium         |
| Active Prompting         | Very High | High             | Medium to High |

---

## Evaluation Using Rubric Method:

The seven techniques are evaluated using a scoring system based on reasoning, correctness, and token efficiency.

**Scoring Criteria:**

- 1 – Poor
- 2 – Fair
- 3 – Average
- 4 – Good
- 5 – Excellent

For token efficiency, a higher score indicates lower token consumption.

| Prompting Technique      | Reasoning (5) | Correctness (5) | Token Efficiency (5) | Total (15) |
| ------------------------ | ------------- | --------------- | -------------------- | ---------- |
| Zero-Shot Prompting      | 3             | 4               | 5                    | 12         |
| Few-Shot Prompting       | 4             | 4               | 4                    | 12         |
| Chain of Thought         | 5             | 5               | 2                    | 12         |
| Persona Pattern          | 4             | 4               | 4                    | 12         |
| Reverse Prompting        | 4             | 4               | 4                    | 12         |
| Graph Prompting          | 4             | 5               | 4                    | 13         |
| Active Prompting         | 5             | 5               | 3                    | 13         |

### Overall Evaluation:

- Zero-Shot Prompting provides quick responses with low token usage.
- Few-Shot Prompting improves output consistency through examples.
- Chain of Thought provides detailed problem-solving steps.
- Persona Pattern generates domain-specific agricultural recommendations.
- Reverse Prompting creates prompts based on desired results.
- Graph Prompting organizes agricultural components and their relationships.
- Active Prompting collects additional information to generate relevant solutions.

Graph Prompting and Active Prompting achieved the highest illustrative scores because they support structured representation and context-based decision-making.

---

## Conclusion:

The seven advanced prompt engineering techniques were successfully implemented using an AI-powered smart agriculture scenario. Each technique demonstrated a different approach to generating AI-based agricultural solutions. The generated outputs were evaluated based on reasoning, correctness, and token usage. The comparison showed that different prompting techniques provide different benefits depending on the requirements of the agricultural application.

## Result:

Thus, the seven advanced prompt engineering techniques were successfully implemented and evaluated using an AI-powered smart agriculture case study.
