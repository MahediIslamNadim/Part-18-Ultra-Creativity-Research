# Lesson 17: Design of Experiments (DOE), Taguchi Orthogonal Arrays ও Response Surface Methodology — ১০০০টি পরীক্ষার বদলে মাত্র ৯টি পরীক্ষায় সেরা রেসিপি বা ইঞ্জিনিয়ারিং প্যারামিটার খুঁজে পাওয়ার বিজ্ঞান

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে আপনি বুঝবেন কেন এক-একটি চলক বদলে পরীক্ষা করা (`OFAT`) সময় নষ্ট করে ও মিথস্ক্রিয়া (Interaction) মিস করে, এবং কীভাবে জাপানি প্রকৌশলী Genichi Taguchi-এর `Orthogonal Arrays (L9)` ও `Signal-to-Noise Ratio` ব্যবহার করে ৮১টি বা ১,০০০টি পরীক্ষার বদলে মাত্র ৯টি পরীক্ষায় সর্বোত্তম ও নির্ভরযোগ্য (Robust) ডিজাইন খুঁজে পাওয়া যায়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-18-Ultra-Creativity-Research` |
| **Difficulty Tier** | `Level 0: Kids → Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫৫ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 07: Experiment Design ও A/B Testing](../07-research-design-and-writing/lesson-07-designing-experiments-ab-testing-and-writing-research-papers.md), [Lesson 15: Zwicky Morphological Box ও Fermi Estimation](../15-morphological-analysis-fermi-estimation-and-first-principles-synthesis/lesson-15-zwicky-morphological-box-fermi-estimation-and-invention-roadmapping.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-02-Thinking-Logic-Math`, `Part-17-CAD-and-Product-Design`, `Part-11-Drones-and-Aerodynamics` |
| **Audio / Visual লিংক** | [অডিও স্ক্রিপ্ট (Plain-Text Bengali Audio)](lesson-17-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ধরুন আপনি একটি `3D Printer`-এ সেরা শক্তিশালী `ESP` ড্রোন ফ্রেম প্রিন্ট করতে চান, অথবা পৃথিবীর সেরা স্বাদের এক কাপ চা বানাতে চান। আপনার হাতে ৪টি কন্ট্রোল নব আছে—তাপমাত্রা, গতি, লেয়ার হাইট ও ফ্যান স্পিড—এবং প্রতিটির ৩টি করে মান (কম, মাঝারি, বেশি) আছে। সবগুলো কম্বিনেশন পরীক্ষা করতে গেলে $3^4 = 81$ বার প্রিন্ট দিতে হবে! আর যদি ৭টি ফ্যাক্টর থাকে, তবে $3^7 = 2,187$ বার পরীক্ষা করতে জীবন শেষ হয়ে যাবে! প্রশ্ন হলো: **জাপানের Toyota বা মহাকাশ গবেষকরা কীভাবে ৮১টি পরীক্ষার বদলে মাত্র ৯টি সুপরিকল্পিত পরীক্ষা করেই সেরা কম্বিনেশনটি নিখুঁতভাবে বের করে ফেলেন?**
* **প্রচলিত ভুল ধারণা (Common Myth):** স্কুল-কলেজে আমাদের শেখানো হয়—"একবারে শুধু একটি জিনিস বদলাও, বাকি সব স্থির রাখো" (যাকে বলে **OFAT — One-Factor-at-a-Time**)। মনে হয় এটাই সবচেয়ে বৈজ্ঞানিক উপায়! কিন্তু বাস্তবে এটি দুটি বড় ফাঁদে পড়ে: (১) এটি প্রচুর সময় ও টাকা নষ্ট করে, এবং (২) দুটি ফ্যাক্টর একসাথে বদলালে যে দারুণ **Interaction Effect** (যেমন বেশি তাপমাত্রার সাথে বেশি গতি মিলে দারুণ ফলাফল দেওয়া) তৈরি হয়, OFAT তা কখনোই ধরতে পারে না!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরুন আপনি মায়ের সাথে মিলে সেরা খিচুড়ি রান্না করতে চান। আপনার ৩টি উপাদান আছে: চাল, ডাল ও পানি—প্রতিটি কম বা বেশি দেওয়া যায়। আপনি যদি প্রতিবার শুধু চাল বদলান কিন্তু পানি না বাড়ান, তবে বেশি চালে খিচুড়ি শক্ত হয়ে যাবে এবং আপনি ভুল করে ভাববেন "বেশি চাল দেওয়া খারাপ"! কিন্তু **Taguchi Orthogonal Array** হলো এমন একটি জাদুর ছক (সুডোকু খেলার মতো সুষম টেবিল), যেখানে মাত্র ৪ বা ৯ বার রান্না করার সময় এমনভাবে চাল, ডাল ও পানি মেশানো হয় যে প্রতিটি উপাদানের প্রতিটি মান ঠিক সমান সংখ্যকবার অন্য সবার সাথে মিশে পরীক্ষা হয়ে যায়। শেষে গড় হিসাব করলেই পরিষ্কার বেরিয়ে আসে কোন উপাদানটি সবচেয়ে গুরুত্বপূর্ণ আর কোন কম্বিনেশনটি সেরা!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি যদি কাগজের প্লেন বানিয়ে সবচেয়ে দূরে ওড়াতে চাও, আর প্লেনের ডানা বড় করো কিন্তু নাকের ওজন না বাড়াও, তবে প্লেনটা উল্টে পড়ে যাবে। দুটো জিনিস একসাথে বদলে কীভাবে কম সময়ে সেরা প্লেন খুঁজে পাওয়া যায়, সেটাই আজকের জাদুর ছক!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Orthogonality বা গাণিতিক সুষমতা):** একটি **Orthogonal Array** (যেমন Taguchi $L_9(3^4)$) হলো এমন একটি ম্যাট্রিক্স যেখানে যেকোনো দুটি কলাম নিলে সবগুলো লেভেল জোড়া `(1,1), (1,2), ..., (3,3)` ঠিক সমান সংখ্যকবার আসে। এর ফলে একটি ফ্যাক্টরের গড় প্রভাব হিসাব করার সময় অন্য ফ্যাক্টরগুলোর প্রভাব গাণিতিকভাবে একে অপরকে কাটাকাটি (Cancel Out) করে দেয়! ফলে ৮১টি পরীক্ষার কাজ মাত্র ৯টি পরীক্ষাতেই হয়ে যায়।
2. **মৌলিক নিয়ম ২ (Robust Design ও Signal-to-Noise Ratio):** শুধু ল্যাবের আদর্শ পরিবেশে সেরা হওয়া যথেষ্ট নয়—আসল দুনিয়ায় বাতাস, আর্দ্রতা, ভোল্টেজ ওঠানামা বা কাঁচামালের মান বদলায় (**Noise Factors**)। Genichi Taguchi শিখিয়েছেন: এমন প্যারামিটার বেছে নাও যেখানে ফলাফল শুধু ভালোই নয়, বরং বাইরের ঝামেলা (Noise) সত্ত্বেও সবচেয়ে **স্থিতিশীল** থাকে! এটি মাপা হয় **Signal-to-Noise Ratio ($S/N$)** দিয়ে।
3. **মৌলিক নিয়ম ৩ (Response Surface Methodology — RSM):** প্রথমে `Taguchi / Fractional Factorial` দিয়ে ১০টি ফ্যাক্টর থেকে সবচেয়ে গুরুত্বপূর্ণ ২–৩টি ফ্যাক্টর (Screening) খুঁজে বের করা হয়। এরপর সেই ২–৩টি ফ্যাক্টরের চারপাশে বক্রতল (**Quadratic Response Surface**) ফিট করে একদম নিখুঁত সর্বোচ্চ চূড়া (True Optimum) বের করা হয়।

```mermaid
flowchart LR
    P["Engineering Problem (k Factors, L Levels)"] --> SCR["Step 1: Taguchi Orthogonal Array (L9 / L16)"]
    SCR --> EXP["Step 2: Run Minimal Randomized Experiments"]
    EXP --> SNR["Step 3: Compute Main Effects & S/N Ratio"]
    SNR --> CONF["Step 4: Confirmation Run (Verify Optimum)"]
    CONF --> RSM["Step 5: Fine-Tune with RSM (If Needed)"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র:**
  ১. **Taguchi Signal-to-Noise Ratio ($S/N$, ডেসিবেল $\text{dB}$ এককে):**
  - **Larger-is-Better** (যেমন ড্রোনের ফ্লাইট টাইম, ব্যাটারি লাইফ, টান-শক্তি):
    $$\frac{S}{N} = -10 \log_{10}\!\left(\frac{1}{n}\sum_{i=1}^{n}\frac{1}{y_i^2}\right)$$
  - **Smaller-is-Better** (যেমন 3D প্রিন্টের ত্রুটি, পাওয়ার লস, ওয়েট):
    $$\frac{S}{N} = -10 \log_{10}\!\left(\frac{1}{n}\sum_{i=1}^{n} y_i^2\right)$$
  - **Nominal-is-Best** (যেমন ঠিক $5.00\text{ V}$ আউটপুট বা ঠিক $10.00\text{ mm}$ মাপ):
    $$\frac{S}{N} = 10 \log_{10}\!\left(\frac{\bar{y}^2}{s^2}\right)$$
  লক্ষ্য করুন: তিনটি ক্ষেত্রেই **বড় $S/N$ মান মানেই ভালো ও বেশি Robust ডিজাইন**!

  ২. **Quadratic Response Surface মডেল (২টি ফ্যাক্টর $x_1, x_2$-এর জন্য):**
  $$y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \beta_{11} x_1^2 + \beta_{22} x_2^2 + \beta_{12} x_1 x_2 + \varepsilon$$
  এখানে $\beta_{12} x_1 x_2$ হলো **Interaction Term**, যা OFAT কখনোই ধরতে পারে না।

* **তুলনামূলক ছক (এক্সপেরিমেন্টাল ডিজাইন পদ্ধতি):**

| পদ্ধতি | ৪ ফ্যাক্টর × ৩ লেভেল পরীক্ষার সংখ্যা | Interaction ধরে? | Noise Robustness মাপে? | কখন ব্যবহার করবেন? |
| :--- | :--- | :--- | :--- | :--- |
| **OFAT (একবারে ১টি)** | ৯–১২টি (অসম্পূর্ণ) | না (বড় দুর্বলতা) | না | শুধু দ্রুত প্রাথমিক ধারণার জন্য |
| **Full Factorial ($3^4$)** | ৮১টি | হ্যাঁ (সবগুলো) | আলাদা রিপিট করলে | পরীক্ষা খুব সস্তা বা কম্পিউটার সিমুলেশন হলে |
| **Taguchi $L_9$ Array** | **মাত্র ৯টি!** | সীমিত (Screening সেরা) | হ্যাঁ ($S/N$ Ratio) | হার্ডওয়্যার, কৃষি, 3D প্রিন্ট ও বাস্তব ল্যাব |
| **RSM (Central Composite)** | ১৫–২০টি (২–৩ ফ্যাক্টরে) | হ্যাঁ + বক্রতা ($x^2$) | আংশিক | শেষ ধাপের সূক্ষ্ম অপ্টিমাইজেশনে |

* **কোড / হার্ডওয়্যার / সিস্টেম ডিজাইন (Runnable Python: শূন্য থেকে Taguchi $L_9(3^4)$ Optimizer — মাত্র ৯ পরীক্ষায় ৮১ কম্বিনেশনের সেরা ডিজাইন খোঁজা):**

```python
import math

# Standard Taguchi L9(3^4) Orthogonal Array: 9 runs, 4 factors (A, B, C, D), 3 levels (0, 1, 2)
L9_ARRAY = [
    (0, 0, 0, 0),
    (0, 1, 1, 1),
    (0, 2, 2, 2),
    (1, 0, 1, 2),
    (1, 1, 2, 0),
    (1, 2, 0, 1),
    (2, 0, 2, 1),
    (2, 1, 0, 2),
    (2, 2, 1, 0),
]

def sn_larger_is_better(measurements: list[float]) -> float:
    mean_inv_sq = sum(1.0 / (y * y) for y in measurements) / len(measurements)
    return -10.0 * math.log10(mean_inv_sq)

# Simulated drone flight-time (minutes) experiment with 4 design knobs:
# A: Prop Pitch (low/med/high), B: Battery Pack, C: Frame Stiffness, D: PID Filter
def simulate_flight_minutes(a: int, b: int, c: int, d: int) -> list[float]:
    # True hidden optimum is (A=1, B=2, C=1, D=0), plus realistic wind noise
    base = 12.0 + [0.0, 4.5, 2.0][a] + [0.0, 2.5, 6.0][b] + [0.5, 3.0, 1.0][c] + [2.0, 1.0, 0.0][d]
    # 3 repeated flights under slight wind variations
    return [round(base - 0.4, 2), round(base, 2), round(base + 0.3, 2)]

if __name__ == "__main__":
    factor_names = ["A (Prop)", "B (Battery)", "C (Frame)", "D (PID)"]
    sn_scores = []
    for run_id, levels in enumerate(L9_ARRAY, 1):
        obs = simulate_flight_minutes(*levels)
        sn = sn_larger_is_better(obs)
        sn_scores.append((levels, sn))
        print(f"Run {run_id}: levels={levels} | flights={obs} min | S/N={sn:.2f} dB")

    # Compute Main-Effect average S/N for each factor and level
    best_combo = []
    print("\n--- Main Effects Analysis ---")
    for fi, fname in enumerate(factor_names):
        level_avgs = []
        for lvl in range(3):
            vals = [sn for (lvls, sn) in sn_scores if lvls[fi] == lvl]
            level_avgs.append(sum(vals) / len(vals))
        best_lvl = max(range(3), key=lambda i: level_avgs[i])
        delta = max(level_avgs) - min(level_avgs)
        best_combo.append(best_lvl)
        print(f"{fname:12s} | Avg S/N: {[round(x, 2) for x in level_avgs]} | Delta={delta:.2f} dB | Best Level={best_lvl}")

    confirm_obs = simulate_flight_minutes(*best_combo)
    print(f"\nPredicted Optimal Combo: {tuple(best_combo)} -> Confirmation Flight: {confirm_obs} min (S/N={sn_larger_is_better(confirm_obs):.2f} dB)")
```

* **Edge Cases ও Failure Modes:**
  1. **Confounding (শক্তিশালী Interaction লুকিয়ে থাকা):** $L_9$ অ্যারেতে যদি ফ্যাক্টর `A` আর `B`-এর মধ্যে খুব প্রবল মিথস্ক্রিয়া (Interaction) থাকে, তবে তা `C` বা `D`-এর ফলাফলের সাথে মিশে বিভ্রান্তি ঘটাতে পারে। তাই **Confirmation Run (নিশ্চিতকরণ পরীক্ষা)** চালানো বাধ্যতামূলক—অনুমান করা সেরা কম্বিনেশনটি বাস্তবে চালিয়ে দেখতে হবে যে আসলেই সেরা ফল আসছে কি না!
  2. **Randomization না করা:** ৯টি পরীক্ষা পরপর একই ক্রমে করলে দুপুরের গরম বা ব্যাটারি ক্ষয়ের (Drift) প্রভাব শেষ পরীক্ষাগুলোকে নষ্ট করে দিতে পারে। তাই পরীক্ষার ক্রম সবসময় র‍্যান্ডম (Randomize) করতে হয়।
  3. **সঠিক Noise Factor বাদ দেওয়া:** শুধু ঘরের ভেতর পরীক্ষা করে সেরা `ESP` বা ড্রোন সেটিং বের করলে বাইরে রোদ-বাতাসে তা ব্যর্থ হতে পারে।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | বিশাল কর্পোরেশনের আছে কোটি টাকার ল্যাব ও হাজারটা পরীক্ষা করার বাজেট; একজন ক্ষুদ্র উদ্ভাবকের আছে সীমিত বাজেট ও সময়। |
| **Dominant Strategy** | **Information-Per-Rupee সর্বোচ্চ করা**—`DOE` ও `Taguchi Orthogonal Arrays` ব্যবহার করে ১০ ভাগের ১ ভাগ খরচে বড় ল্যাবের সমান বৈজ্ঞানিক নিশ্চয়তা অর্জন করা। |
| **Red-Ocean / Exploitation Trap** | কোনো পরিকল্পনা ছাড়াই এলোমেলো "Trial and Error" (আন্দাজে বদলানো) চালিয়ে যাওয়া—যাতে মাসের পর মাস সময় ও উপাদান নষ্ট হয় কিন্তু বোঝা যায় না আসল উন্নতি কোন কারণে হলো। |
| **Second-Order Effects** | `Taguchi Robust Design` ১৯৭০–৮০ দশকে জাপানের গাড়ি ও ইলেকট্রনিক্স শিল্পকে (Toyota, Sony) আমেরিকার চেয়ে অনেক বেশি নির্ভরযোগ্য ও সাশ্রয়ী করে তুলেছিল। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** ইসলামে **অপচয় না করা (ইসরাফ বর্জন)** এবং **সুশৃঙ্খল প্রজ্ঞা (হিকমাহ ও ইতকান)**-এর ওপর গভীর জোর দেওয়া হয়েছে। এলোমেলো অনুমান করে সময়, অর্থ ও সম্পদ নষ্ট না করে সুশৃঙ্খল গণিত দিয়ে সত্য অনুসন্ধান করা প্রকৃত ইতকান (Excellence)।
* **নৈতিক সীমারেখা (Red Lines):** পরীক্ষায় যে রানগুলো নিজের পছন্দের ফলাফল দেয়নি সেগুলো গোপন করে ফেলা (**Cherry-Picking / P-Hacking**) অথবা Confirmation Run না চালিয়েই ভুয়া দাবি করা চরম বৈজ্ঞানিক অসততা।
* **আত্মমূল্যায়ন প্রশ্ন:** আমার কোনো প্রজেক্ট বা পরীক্ষায় অপ্রত্যাশিত খারাপ ফলাফল এলে আমি কি তা সৎভাবে নোট করি এবং শেখার সুযোগ হিসেবে দেখি, নাকি লুকিয়ে ফেলি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** **জৈব কৃষি (Organic Farming)**-তে নতুন ফসলের ফলন বাড়াতে `Taguchi L9` অবিশ্বাস্য কাজ করে! ধরুন আপনি জমিতে ৩ ধরনের জৈব সার, ৩টি সেচের সময়সূচি, ৩টি বীজের দূরত্ব এবং ৩টি মালচিং পদ্ধতি পরীক্ষা করতে চান—৮১টি আলাদা প্লট বানানোর বদলে মাত্র **৯টি ছোট প্লটে** এক মৌসুমেই সিলেটের মাটির জন্য সবচেয়ে Robust ও লাভজনক চাষপদ্ধতি বের করা সম্ভব!
* **"What If?" চ্যালেঞ্জ:** ধরুন আপনি আপনার ইউটিউব চ্যানেলের ভিডিওর Retention বাড়াতে চান। ৪টি ফ্যাক্টর হলো: প্রথম ৩ সেকেন্ডের হুক স্টাইল, ব্যাকগ্রাউন্ড সাউন্ড লেভেল, ভিজ্যুয়াল কাটের গতি এবং সাবটাইটেল স্টাইল। কীভাবে আপনি মাত্র ৯টি শর্টস ভিডিওতে `Taguchi L9` প্রয়োগ করে কোন ফ্যাক্টরটি দর্শকদের সবচেয়ে বেশি ধরে রাখে তা বৈজ্ঞানিকভাবে বের করবেন?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (শিশু ও নতুনদের জন্য — ৳০ হোম এক্সপেরিমেন্ট ও Feynman Test):**
   * **৳০ কাগজের হেলিকপ্টার Taguchi $L_4$ পরীক্ষা:** পুরনো খাতার কাগজ কেটে ৪টি কাগজের রোটর হেলিকপ্টার বানান (৩টি ফ্যাক্টর, ২টি লেভেল: A=ডানা লম্বা/খাটো, B=ডানা চওড়া/সরু, C=নিচে ১টি/২টি পেপার-ক্লিপ)। $L_4$ ছক অনুযায়ী ৪টি কম্বিনেশন `(0,0,0), (0,1,1), (1,0,1), (1,1,0)` ছাদ বা উঁচু জায়গা থেকে ছেড়ে মোবাইলের স্টপওয়াচে মাপুন কোনটি সবচেয়ে বেশি সময় বাতাসে ভেসে থাকে! তারপর মেইন-ইফেক্ট হিসাব করে সেরা কম্বিনেশনটি বানিয়ে প্রমাণ করুন।
   * **Feynman Test:** "একবারে শুধু একটি জিনিস বদলানোর চেয়ে Taguchi-র ছক কেন ১০ গুণ স্মার্ট?"—তা ৩ বাক্যে বুঝিয়ে বলুন।
2. **Level 2–3 (Builder / Engineer):**
   * উপরের Python কোডটি চালিয়ে দেখুন কীভাবে মাত্র ৯টি রানেই `(1, 2, 1, 0)` আসল অপ্টিমামটি বের হয়ে আসে এবং কোন ফ্যাক্টরের `Delta` সবচেয়ে বড় (অর্থাৎ কোনটি সবচেয়ে প্রভাবশালী)। এবার এতে `A` ও `B`-এর মধ্যে একটি Interaction টার্ম যোগ করে পরীক্ষা করুন কী ঘটে!
3. **PhD+ (Research & Invention):**
   * **Bayesian Optimization (Gaussian Processes)** কীভাবে `DOE`-এর পরবর্তী প্রজন্ম হিসেবে AI হাইপারপ্যারামিটার টিউনিং ও নতুন ব্যাটারি ম্যাটেরিয়াল আবিষ্কারে কম পরীক্ষায় গ্লোবাল অপ্টিমাম খুঁজে বের করে, তা `Taguchi DOE`-এর সাথে তুলনা করে ১ পাতার রিসার্চ নোট লিখুন।

## ৯. নিজেকে যাচাই করুন (Self-Check Questions)

1. ৪টি ফ্যাক্টরের প্রতিটি ৩টি করে মান থাকলে সব কম্বিনেশন পরীক্ষা করতে কতটি রান লাগে, আর Taguchi $L_9$ অ্যারেতে কতটি রান লাগে?
   <details><summary>উত্তর দেখুন</summary>সব কম্বিনেশন (Full Factorial) পরীক্ষা করতে $3^4 = 81$টি রান লাগে, কিন্তু Taguchi $L_9$ Orthogonal Array ব্যবহার করলে মাত্র ৯টি রানেই প্রতিটি ফ্যাক্টরের প্রধান প্রভাব (Main Effects) ও সেরা কম্বিনেশন অনুমান করা যায়।</details>

2. `Taguchi`-এর **Signal-to-Noise Ratio ($S/N$)** শুধু গড় মান (Average)-এর চেয়ে ভালো কেন?
   <details><summary>উত্তর দেখুন</summary>শুধু গড় মান বেশি হলেই ডিজাইন ভালো হয় না—যদি পরিবেশ একটু বদলালেই ফলাফল ব্যাপক ওঠানামা করে (High Variance), তবে বাস্তবে সেটি ব্যর্থ হবে। $S/N$ Ratio গড় মান ও স্থিতিশীলতা (কম ওঠানামা) দুটোই একসাথে মাপে।</details>

3. Taguchi বিশ্লেষণের পর **Confirmation Run (নিশ্চিতকরণ পরীক্ষা)** করা বাধ্যতামূলক কেন?
   <details><summary>উত্তর দেখুন</summary>কারণ ভগ্নাংশীয় (Fractional) পরীক্ষায় লুকানো Interaction Effect থাকতে পারে এবং অনুমান করা সেরা কম্বিনেশনটি হয়তো প্রথম ৯টি পরীক্ষার মধ্যে সরাসরি ছিলই না। তাই সেটি বাস্তবে চালিয়ে যাচাই না করা পর্যন্ত ফলাফল চূড়ান্ত ধরা যায় না।</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (`OFAT` বনাম `Orthogonal Array` ও `Interaction Effect` বোঝাতে পারি)।
- [ ] `Taguchi L9`, `S/N Ratio` এবং `RSM`-এর মূল গণিত ও `Confounding` সীমাবদ্ধতা বুঝেছি।
- [ ] Python কোড চালিয়ে ৯টি রানে অপ্টিমাল প্যারামিটার ও `Delta` র‍্যাংকিং যাচাই করেছি।
- [ ] `Game Theory` (কম খরচে সর্বোচ্চ তথ্য) ও বৈজ্ঞানিক সততা (Cherry-Picking বর্জন) বিশ্লেষণ করেছি।
- [ ] **Build-from-Scratch Challenge** (৳০ কাগজের হেলিকপ্টার $L_4$ পরীক্ষা) সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 16: Technology S-Curves, Disruptive Innovation ও Patent Landscaping](../16-analogical-design-patent-landscapes-and-technology-s-curves/lesson-16-technology-s-curves-disruptive-innovation-and-patent-landscaping.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 18: প্রস্তুত হচ্ছে` |
