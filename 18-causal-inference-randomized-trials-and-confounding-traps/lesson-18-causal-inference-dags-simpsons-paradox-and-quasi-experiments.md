# Lesson 18: Causal Inference, DAGs, Simpson's Paradox ও Quasi-Experiments — 'একসাথে ঘটলেই কারণ নয়' প্রমাণ করার গাণিতিক বিজ্ঞান

> **এক লাইনের মূল কথা:** কেবল ডেটার Correlation দেখে বিভ্রান্ত না হয়ে Judea Pearl-এর Causal Ladder, Directed Acyclic Graphs (DAGs), Confounding Trap, Simpson's Paradox এবং Difference-in-Differences (DiD) ব্যবহার করে বাস্তব দুনিয়ার যেকোনো নীতি, ব্যবসা বা গবেষণার প্রকৃত কার্যকারণ (Causation) প্রমাণ করার ক্ষমতা অর্জন করবে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-18-Ultra-Creativity-Research` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | ৪৫ মিনিট পড়া + ৬০ মিনিট Build Challenge |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 17: Design of Experiments (DOE) ও Taguchi L9](../17-design-of-experiments-taguchi-and-orthogonal-arrays/lesson-17-design-of-experiments-taguchi-orthogonal-arrays-and-rsm.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-02-Mathematics`, `Part-05-Game-Theory-and-World`, `Part-15-AI-Math-and-Deep-Learning` |
| **Audio / Visual লিংক** | [প্লেইন-টেক্সট বাংলা অডিও স্ক্রিপ্ট](./lesson-18-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** একটি গবেষণায় দেখা গেল, যে শহরে আইসক্রিম বিক্রি বেশি হয়, ঠিক সেই মাসগুলোতে নদীতে ডুবে যাওয়ার ঘটনাও বেশি ঘটে! আবার আরেকটি কৃষি রিপোর্টে দেখা গেল, **পদ্ধতি B** শুকনো জমিতেও বেশি ফসল দেয় (`65%` বনাম `60%`) এবং ভেজা জমিতেও বেশি ফসল দেয় (`96%` বনাম `90%`) — কিন্তু সব জমির গড় হিসাব করলে হঠাৎ দেখা গেল **পদ্ধতি A** জিতে গেছে (`84%` বনাম `71.2%`)! এটা কীভাবে সম্ভব যে প্রতিটি আলাদা গ্রুপে যে হেরেছে, মোট গড়ে সেই জিতে গেল?
* **প্রচলিত ভুল ধারণা (Common Myth):** মানুষ এবং সাধারণ Machine Learning মডেল ধরে নেয়, "যদি $X$ বাড়লে $Y$ বাড়ে, তবে $X$-ই নিশ্চয়ই $Y$-এর কারণ।" এই ভয়ঙ্কর ভ্রান্তিই হলো **Correlation vs. Causation Trap** — যার কারণে লক্ষ কোটি টাকার ভুল সিদ্ধান্ত নেওয়া হয়।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** প্রতিদিন সকালে মোরগ ডাকে, আর তার কিছুক্ষণ পরেই সূর্য ওঠে। এখন একটা বাচ্চা যদি ভাবে, "মোরগ ডাকে বলেই সূর্য ওঠে, তাই মোরগকে চুপ করালে সকাল হবে না!" — তাহলে কী হবে? মোরগ না ডাকলেও সূর্য ঠিকই উঠবে! আবার আইসক্রিম খেলে মানুষ নদীতে ডোবে না; আসলে **প্রচণ্ড গরম (লুকানো তৃতীয় কারণ বা Confounder)** মানুষকে একদিকে আইসক্রিম খেতে বাধ্য করে, অন্যদিকে নদীতে সাঁতার কাটতে নামায়!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো দেখেছ রাস্তায় অনেক মানুষ ছাতা খুললেই বৃষ্টি নামে? আচ্ছা, ছাতা খুললে কি আকাশ থেকে বৃষ্টি নামে, নাকি বৃষ্টি নামে বলে মানুষ ছাতা খোলে? আজ আমরা গোয়েন্দাদের মতো সত্যিকারের 'কারণ' আর 'নকল মিল' আলাদা করার জাদু শিখব।"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (The Causal Ladder — Judea Pearl):** কার্যকারণ বোঝার ৩টি ধাপ আছে:
   - **স্তর ১ — Association ($P(Y|X)$):** দেখা (Seeing) — "যারা ওষুধ খেল, তারা কি সুস্থ হলো?"
   - **স্তর ২ — Intervention ($P(Y|do(X))$):** করা (Doing) — "আমি যদি জোর করে সবাইকে ওষুধ দিই, তাহলে কী ঘটবে?"
   - **স্তর ৩ — Counterfactuals:** কল্পনা করা (Imagining) — "সে যদি ওষুধটা না খেত, তবে কি মারা যেত?"
2. **মৌলিক নিয়ম ২ (Confounder vs. Collider in DAGs):** একটি তীরচিহ্নযুক্ত গ্রাফ বা **DAG (Directed Acyclic Graph)** এঁকে লুকানো তৃতীয় কারণ বা **Confounder ($Z$)** চিনতে হয় ($X \leftarrow Z \rightarrow Y$)। Confounder-কে নিয়ন্ত্রণ (Control) না করলে **Simpson's Paradox** তৈরি হয়। কিন্তু কখনোই **Collider ($X \rightarrow C \leftarrow Y$)**-কে কন্ট্রোল করা যাবে না, নইলে মিথ্যা সম্পর্ক তৈরি হয়!
3. **কারণ ও ফলাফল (Cause & Effect):** বাস্তব দুনিয়ায় যখন Randomized Controlled Trial (RCT) করা সম্ভব নয় (যেমন একটি পুরো জেলার আইন বা আবহাওয়া বদলানো), তখন গবেষকরা **Difference-in-Differences (DiD)** ব্যবহার করেন — যেখানে পরিবর্তনের আগে ও পরের ব্যবধানকে একটি কন্ট্রোল গ্রুপের স্বাভাবিক ট্রেন্ড থেকে বিয়োগ করে প্রকৃত কার্যকারণ বের করা হয়।

```mermaid
flowchart TD
    Z["লুকানো কারণ / Confounder (যেমন: গরম আবহাওয়া বা মাটির ধরন)"] --> X["ঘটনা X (যেমন: আইসক্রিম বিক্রি বা সেচ পদ্ধতি)"]
    Z --> Y["ফলাফল Y (যেমন: নদীতে সাঁতার বা ফসলের ফলন)"]
    X -. "মিথ্যা Correlation (আসল কারণ নয়!)" .-> Y
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র:**
  ১. **Backdoor Adjustment Formula (Confounder $Z$ বাদ দিয়ে প্রকৃত $do(X)$ গণনা):**
  $$P(Y \mid do(X = x)) = \sum_{z} P(Y \mid X = x, Z = z) \, P(Z = z)$$
  ২. **Difference-in-Differences (DiD) Estimator:** ট্রিটমেন্ট গ্রুপ ($T$) ও কন্ট্রোল গ্রুপ ($C$)-এর আগে ($0$) এবং পরের ($1$) গড় ফলাফল হলে প্রকৃত Causal Effect ($\hat{\delta}_{\text{DiD}}$):
  $$\hat{\delta}_{\text{DiD}} = \left(\bar{Y}_{T,1} - \bar{Y}_{T,0}\right) - \left(\bar{Y}_{C,1} - \bar{Y}_{C,0}\right)$$

* **গবেষণা পদ্ধতির তুলনামূলক টেবিল:**

| পদ্ধতি | Confounder সামলানোর উপায় | বাস্তব প্রয়োগের খরচ | প্রধান অনুমান (Assumption) |
| :--- | :--- | :--- | :--- |
| **Naive Correlation** | সামলাতে পারে না (বিপজ্জনক) | শূন্য | কোনো Confounder নেই (প্রায়ই মিথ্যা) |
| **RCT (Randomized Trial)** | লটারি/র‍্যান্ডমাইজেশন দিয়ে সমান করে | খুব বেশি / অনেক সময় অনৈতিক | স্যাম্পল সাইজ পর্যাপ্ত ও কোনো লিকেজ নেই |
| **Difference-in-Differences** | সময়ের স্বাভাবিক ট্রেন্ড বিয়োগ করে | কম (ঐতিহাসিক ডেটাতেই চলে) | Parallel Trends (ট্রিটমেন্ট না হলে উভয়ের গ্রাফ সমান্তরাল থাকত) |
| **Instrumental Variable (IV)** | প্রাকৃতিক লটারি (Instrument) ব্যবহার করে | মাঝারি | Instrument শুধু $X$-এর মাধ্যমেই $Y$-কে প্রভাবিত করে |

* **কোড / হার্ডওয়্যার / সিস্টেম ডিজাইন (যাচাইকৃত Python সিমুলেশন — Simpson's Paradox ও DiD):**

```python
# ১. Simpson's Paradox: শুকনো ও ভেজা জমিতে সেচ পদ্ধতি A বনাম B
# ফরম্যাট: (সফল প্লট, মোট প্লট)
data = {
    "Method_A": {"Dry": (30, 50), "Wet": (180, 200)},
    "Method_B": {"Dry": (130, 200), "Wet": (48, 50)},
}

print("--- Simpson's Paradox Demonstration ---")
for method, strata in data.items():
    tot_s = strata["Dry"][0] + strata["Wet"][0]
    tot_n = strata["Dry"][1] + strata["Wet"][1]
    dry_rate = strata["Dry"][0] / strata["Dry"][1] * 100
    wet_rate = strata["Wet"][0] / strata["Wet"][1] * 100
    agg_rate = tot_s / tot_n * 100
    print(f"{method} | Dry Soil: {dry_rate:.1f}% | Wet Soil: {wet_rate:.1f}% | Overall Aggregate: {agg_rate:.1f}%")

# ২. Difference-in-Differences (DiD): স্মার্ট সেন্সর খামার (Treatment) বনাম সাধারণ খামার (Control)
# ফলন (কেজি/বিঘা)
treat_before, treat_after = 400, 520
ctrl_before, ctrl_after = 380, 430
did_effect = (treat_after - treat_before) - (ctrl_after - ctrl_before)
print("\n--- Difference-in-Differences (DiD) ---")
print(f"Treatment Change: +{treat_after-treat_before} kg | Control Trend: +{ctrl_after-ctrl_before} kg | True Causal Effect: +{did_effect} kg/bigha")
```

* **যাচাইকৃত আউটপুট (Verified Output):**
```text
--- Simpson's Paradox Demonstration ---
Method_A | Dry Soil: 60.0% | Wet Soil: 90.0% | Overall Aggregate: 84.0%
Method_B | Dry Soil: 65.0% | Wet Soil: 96.0% | Overall Aggregate: 71.2%

--- Difference-in-Differences (DiD) ---
Treatment Change: +120 kg | Control Trend: +50 kg | True Causal Effect: +70 kg/bigha
```

* **Edge Cases ও Failure Modes:**
  1. **Violation of Parallel Trends:** যদি ট্রিটমেন্ট খামারে সেন্সর বসানোর পাশাপাশি নতুন উন্নত বীজও ব্যবহার করা হয়, তবে DiD-এর হিসাব ভুল হবে।
  2. **Survivorship Bias (Collider Bias):** কেবল সফল স্টার্টআপ বা যুদ্ধ থেকে ফিরে আসা প্লেনের বুলেট-দাগ দেখে সিদ্ধান্ত নিলে আসল কারণ উল্টো দেখাবে (Abraham Wald-এর বিখ্যাত দ্বিতীয় বিশ্বযুদ্ধের প্লেন উদাহরণ)।
  3. **Reverse Causality:** "পুলিশের সংখ্যা বেশি যেখানে, অপরাধও বেশি সেখানে" — পুলিশ অপরাধ বাড়ায় না, বরং অপরাধ বেশি বলেই সেখানে বেশি পুলিশ পাঠানো হয়েছে!

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | মার্কেটার বা রাজনীতিবিদ চায় যেকোনোভাবে নিজের সাফল্য দেখাতে; বিজ্ঞানী ও বুদ্ধিমান ক্রেতা চায় আসল কার্যকারণ জানতে। |
| **Dominant Strategy** | কোনো বড় দাবি বা গ্রাফ দেখলেই প্রথম প্রশ্ন করা: *"এর Counterfactual (না করলে কী হতো) এবং Confounder কী?"* |
| **Red-Ocean / Exploitation Trap** | অসৎ বিজ্ঞাপনদাতারা Simpson's Paradox ও Cherry-Picked Correlation দেখিয়ে অকার্যকর কোর্স, ওষুধ বা বিনিয়োগ বিক্রি করে। |
| **Second-Order Effects** | Causal Inference জানলে সমাজে গুজব, কুসংস্কার ও ভুয়া ডেটা-চালিত নীতি কমে গিয়ে প্রকৃত সমস্যার মূলে বিনিয়োগ সম্ভব হয়। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** পবিত্র কুরআনে আল্লাহ বারবার নির্দেশ দিয়েছেন, *"হে মুমিনগণ, কোনো পাপাচারী যদি তোমাদের কাছে কোনো সংবাদ নিয়ে আসে, তবে তা যাচাই (তাবাইয়ুন) করে নাও"* (সূরা হুজুরাত ৪৯:৬)। কেবল বাহ্যিক মিল দেখে কাউকে দোষারোপ বা সিদ্ধান্ত নেওয়া অন্যায়; সত্যিকারের কারণ যাচাই করাই ন্যায়বিচারের ভিত্তি।
* **নৈতিক সীমারেখা (Red Lines):** গবেষণায় ডেটা ইচ্ছামতো গ্রুপ করে (p-hacking বা Aggregation Trick) মিথ্যা ফলাফল দেখানো বৈজ্ঞানিক খেয়ানত।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি কি কখনো নিজের পছন্দের মতামতকে সঠিক প্রমাণ করার জন্য লুকানো Confounder-কে ইচ্ছে করে এড়িয়ে গেছি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** একজন দক্ষ **মোবাইল রিপেয়ার বা হার্ডওয়্যার ইঞ্জিনিয়ার** যখন শর্ট-সার্কিট খোঁজেন, তখন তিনি ঠিক Judea Pearl-এর $do(X)$ অপারেটর ব্যবহার করেন! শুধু ভোল্টেজ মাপা হলো *Seeing ($P(Y|X)$)*, আর একটি নির্দিষ্ট ক্যাপাসিটর তুলে নিয়ে শর্ট গেল কি না পরীক্ষা করা হলো *Intervention ($do(X)$)*!
* **ESP ও হার্ডওয়্যার সংযোগ:** তোমার খামারে যদি দুটি পাশাপাশি জমির একটিতে **ESP** সয়েল-ময়েশ্চার অটো-ইরিগেশন বসাও আর অন্যটিতে সাধারণ সেচ রাখো, তবে দুই মৌসুমের ফলনে DiD সূত্র বসিয়ে তুমি ১০০% বৈজ্ঞানিকভাবে প্রমাণ করতে পারবে আবহাওয়া ভালো হওয়ার কারণে নয়, বরং তোমার ESP সিস্টেমের কারণেই ঠিক কত কেজি বাড়তি ফসল হয়েছে!
* **"What If?" চ্যালেঞ্জ:** কী হবে যদি প্রতিটি সরকারি বা ব্যবসায়িক প্রজেক্টের বাজেট অনুমোদনের আগে একটি বাধ্যতামূলক ১-পৃষ্ঠার **Causal DAG** ও **Counterfactual Plan** জমা দেওয়ার নিয়ম চালু করা হয়?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও Feynman Test):** একটি কাগজে এমন ৩টি বাস্তব উদাহরণ লেখো যেখানে দুটি ঘটনা একসাথে ঘটে কিন্তু একটি আরেকটির কারণ নয় (যেমন: জুতা বড় হলে পড়াশোনার ক্লাস বড় হয় — Confounder হলো বয়স!)। এরপর 'মোরগ ও সূর্য ওঠা' গল্প দিয়ে ৫ বছরের শিশুকে Correlation বনাম Causation বুঝিয়ে **Feynman Test** পাস করো।
2. **Level 2–3 (Builder / Engineer):** উপরের Python কোডে `Method_A` ও `Method_B`-এর স্যাম্পল সাইজ পরিবর্তন করে দেখো কোন অনুপাতে Simpson's Paradox অদৃশ্য হয়ে যায়। এরপর তোমার নিজের পড়াশোনা বা ব্যবসার একটি অভ্যাস (যেমন সকাল ৬টায় ঘুম থেকে ওঠা) নিয়ে ২ সপ্তাহের আগে-পরের ডেটা লিখে একটি Causal DAG আঁকো।
3. **PhD+ (Research & Invention):** **Judea Pearl-এর *The Book of Why*** এবং অর্থনীতিতে নোবেলজয়ী (২০২১) **David Card ও Alan Krueger-এর Minimum Wage DiD স্টাডি** বিশ্লেষণ করো এবং কীভাবে প্রাকৃতিক পরীক্ষা (Natural Experiments) দিয়ে সামাজিক বিজ্ঞানকে ল্যাবের সমমানের করা যায় তা নোট করো।

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. উপরের Python সিমুলেশনে `Method_B` শুকনো (`65%` vs `60%`) এবং ভেজা (`96%` vs `90%`) উভয় জমিতেই ভালো হওয়া সত্ত্বেও মোট গড়ে `Method_A` (`84.0%` vs `71.2%`) জিতে গেল কেন?
<details>
<summary>উত্তর দেখো</summary>
কারণ এখানে 'মাটির ধরন' একটি Confounder। `Method_A` বেশিরভাগ (২০০টি) সহজ ভেজা জমিতে পরীক্ষা করা হয়েছিল, আর `Method_B` বেশিরভাগ (২০০টি) কঠিন শুকনো জমিতে পরীক্ষা করা হয়েছিল।
</details>

2. DiD সিমুলেশনে স্মার্ট সেন্সর বসানোর পর খামারের ফলন `+120 kg` বাড়লেও প্রকৃত Causal Effect `+70 kg` ধরা হলো কেন?
<details>
<summary>উত্তর দেখো</summary>
কারণ সেন্সর ছাড়া কন্ট্রোল খামারেও ওই মৌসুমে ভালো আবহাওয়ার কারণে ফলন `+50 kg` বেড়েছিল। তাই `+120 - 50 = +70 kg`-ই হলো সেন্সরের প্রকৃত অবদান।
</details>

3. মোরগ ডাকা আর সূর্য ওঠার মধ্যে কোনটি Judea Pearl-এর Causal Ladder-এর স্তর ২ (`do(X)`) পরীক্ষা?
<details>
<summary>উত্তর দেখো</summary>
একদিন মোরগকে সাউন্ডপ্রুফ ঘরে রেখে (Intervention বা `do(Silence)`) দেখা যে সূর্য তবুও ওঠে কি না।
</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (মোরগ ও সূর্যের উপমা দিয়ে Correlation vs Causation বোঝাতে পারি)।
- [ ] `Causal Ladder`, `DAG`, `Confounder`, `Simpson's Paradox` ও `DiD` সূত্র বুঝেছি।
- [ ] `Survivorship Bias` ও ভুয়া বিজ্ঞাপনের ফাঁদ (Game Theory) চিনতে পারি।
- [ ] **Build-from-Scratch Challenge** সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 17: Design of Experiments ও Taguchi L9](../17-design-of-experiments-taguchi-and-orthogonal-arrays/lesson-17-design-of-experiments-taguchi-orthogonal-arrays-and-rsm.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 19 (আসছে)` |
