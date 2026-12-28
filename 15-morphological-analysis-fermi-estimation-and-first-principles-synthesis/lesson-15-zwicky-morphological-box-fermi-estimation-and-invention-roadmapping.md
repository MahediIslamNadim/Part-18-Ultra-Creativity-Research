# Lesson 15: Zwicky Morphological Box, Fermi Estimation ও Order-of-Magnitude Thinking — শূন্য বাজেটে কয়েক মিনিটে ১০০টি মৌলিক উদ্ভাবনের ধারণা বের করা ও যাচাই করার বিজ্ঞান

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে কীভাবে **Zwicky Morphological Box** দিয়ে এলোমেলো অনুপ্রেরণার অপেক্ষা না করেই পদ্ধতিগতভাবে শয়ে শয়ে নতুন উদ্ভাবনের ধারণা তৈরি করা যায় এবং **Fermi Estimation** দিয়ে ১ টাকাও খরচ করার আগেই মাত্র ২ মিনিটে কাগজের পেছনে হিসাব করে সেরা ও বাস্তবসম্মত ধারণাটি বেছে নেওয়া যায়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-18-Ultra-Creativity-Research` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫৫ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 03: Inversion ও Cross-Domain Analogy](../03-problem-solving-and-inventions/lesson-03-inversion-analogy-and-first-principles-inventions.md), [Lesson 14: Red-Teaming, Pre-Mortems ও Anti-Fragile Research](../14-red-teaming-your-own-ideas-premortems-and-anti-fragile-research/lesson-14-red-teaming-your-own-ideas-premortems-and-anti-fragile-research.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-02-Thinking-Logic-Math`, `Part-05-Game-Theory-and-World`, `Part-19-Capstone-Inventions` |
| **Audio / Visual লিংক** | [Lesson 15 প্লেইন-টেক্সট অডিও স্ক্রিপ্ট](lesson-15-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ১৯৪০-এর দশকে জ্যোতির্বিজ্ঞানী **Fritz Zwicky** (যিনি ডার্ক ম্যাটার ও নিউট্রন স্টারের ধারণা দিয়েছিলেন) কেবল একটি কাগজের ছক এঁকেই মাত্র কয়েক সপ্তাহে ৫৭৬ ধরনের জেট ও রকেট ইঞ্জিন ডিজাইন বের করে ফেলেছিলেন—যার মধ্যে অনেকগুলো মানুষ আগে কল্পনাও করেনি! অন্যদিকে নোবেলজয়ী পদার্থবিজ্ঞানী **Enrico Fermi** ১৯৪৫ সালে প্রথম পারমাণবিক পরীক্ষার সময় কোনো যন্ত্র ছাড়াই বাতাসে কয়েক টুকরো কাগজ ছেড়ে দিয়ে সেগুলো কত ফুট দূরে উড়ে গেল তা দেখেই মাত্র ৪০ সেকেন্ডে বোমার শক্তি (`10 kilotons`) প্রায় নিখুঁতভাবে বলে দিয়েছিলেন! প্রশ্ন হলো: **নতুন আবিষ্কার কি শুধুই "জিনিয়াসদের হঠাৎ মাথায় আসা বিদ্যুৎ-চমক", নাকি এমন কোনো গাণিতিক পদ্ধতি আছে যা ব্যবহার করে যেকোনো মানুষ আজই ১০০টি মৌলিক আইডিয়া বের করে ৫ মিনিটে অকেজোগুলো বাদ দিয়ে ১টি গেম-চেঞ্জার আবিষ্কার খুঁজে নিতে পারে?**
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই মনে করেন, সৃজনশীলতা (`Creativity`) মানেই কোনো নিয়ম না মেনে বসে বসে "ইউরেকা!" মুহূর্তের অপেক্ষা করা, আর কোনো আইডিয়া কাজ করবে কি না তা বুঝতে হলে কয়েক লাখ টাকা খরচ করে ল্যাব বা প্রোটোটাইপ বানাতে হয়। বাস্তবে অনিয়ন্ত্রিত ব্রেনস্টর্মিংয়ে মানুষ ঘুরেফিরে একই ৩–৪টি পরিচিত আইডিয়া ভাবে! আর **Morphological Box** + **Fermi Estimation** একসাথে ব্যবহার করলে ১ টাকা খরচ না করেই অপ্রত্যাশিত নতুন সমাধান বের করা ও তার পদার্থবিজ্ঞান-ভিত্তিক সম্ভাব্যতা যাচাই করা যায়।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):**
  - **Zwicky Morphological Box:** ধরো তুমি নতুন এক ধরনের মজার স্যান্ডউইচ বানাতে চাও। তুমি ৩টি কলাম বানালে: প্রথম কলামে ৪ রকম রুটি, দ্বিতীয় কলামে ৪ রকম ভর্তা/সবজি, তৃতীয় কলামে ৪ রকম সস। এবার প্রতিটি কলাম থেকে একটি করে বেছে নিলে মোট $4 \times 4 \times 4 = 64$ রকমের নতুন স্যান্ডউইচ তৈরি হয়ে গেল—যার অর্ধেক তুমি আগে কখনো কল্পনাই করোনি! ইঞ্জিনিয়াররা ঠিক এভাবেই শক্তি-উৎস, সেন্সর, বডি ও কাজের ধরনকে কলামে সাজিয়ে শত শত নতুন যন্ত্র আবিষ্কার করে!
  - **Fermi Estimation:** ধরো কেউ তোমাকে জিজ্ঞেস করল, "তোমার পুরো শহরে কয়জন সাইকেল মিস্ত্রি আছে?" তুমি গুগল ছাড়াই ভাঙতে শুরু করলে: শহরে মানুষ প্রায় ২ লাখ $\rightarrow$ প্রতি পরিবারে ৪ জন মানে ৫০ হাজার পরিবার $\rightarrow$ প্রতি ৫ পরিবারে ১টি সাইকেল মানে ১০ হাজার সাইকেল $\rightarrow$ প্রতিটি সাইকেল বছরে ২ বার ঠিক করতে হলে বছরে ২০ হাজার কাজ $\rightarrow$ একজন মিস্ত্রি দিনে ৪টি করে বছরে প্রায় ১,০০০ কাজ করে $\rightarrow$ তাহলে শহরে মিস্ত্রি আছে প্রায় ২০ জন! আসল সংখ্যা ১৫ থেকে ৩০-এর মধ্যেই হবে! বড় প্রশ্নকে ছোট পরিচিত টুকরোয় ভেঙে ফেলাই হলো **Fermi Estimation**।
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি জানো, আমাদের মাথায় যখন কোনো নতুন আইডিয়া আসে না, তখন একটা জাদুর ছক এঁকে এক মিনিটেই ৫০টা নতুন আবিষ্কারের আইডিয়া বানানো যায়? শুধু যন্ত্রটার ৩–৪টা অংশ আলাদা করে লিখে বিভিন্নভাবে জুড়ে দাও! তারপর ছোট ছোট অঙ্ক কষে দেখো কোনটা সত্যিই বানানো সম্ভব। বড় বিজ্ঞানীরা ঠিক এই খেলাটাই খেলেন!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **Combinatorial Explosion of Solutions (`Zwicky Morphological Box`):**
   যেকোনো জটিল সমস্যাকে $k$টি স্বাধীন মাত্রায় (`Independent Parameters`, যেমন: `Power Source`, `Sensing`, `Actuation`, `Communication`) ভাগ করো। প্রতিটি মাত্রায় $m_i$টি বিকল্প থাকলে মোট সম্ভাব্য উদ্ভাবন ক্ষেত্র (`Design Space`) হলো:
   $$N_{\text{total}} = \prod_{i=1}^{k} m_i$$
   এর ভেতর ৯০% কম্বিনেশন হবে অদ্ভুত বা অসম্ভব, কিন্তু বাকি ১০%-এর মধ্যেই লুকিয়ে থাকে এমন সব **Blue-Ocean Invention** যা প্রতিযোগীরা কখনো ভেবেই দেখেনি!
2. **Error Cancellation in Fermi Estimation (`Geometric Mean`):**
   একটি বড় অজানা সংখ্যাকে $n$টি স্বাধীন ছোট অনুমানে ভাঙলে ($X = x_1 \cdot x_2 \cdots x_n$), কিছু অনুমান একটু বেশি হবে আর কিছু একটু কম হবে—ফলে `Central Limit Theorem`-এর কারণে লগারিদম স্কেলে ভুলগুলো একে অপরকে কাটাকাটি করে দেয়! তাই প্রতিটি ধাপ ২–৩ গুণ ভুল হলেও চূড়ান্ত উত্তরটি প্রায়ই **একই Order of Magnitude ($10^k$)**-এর ভেতর থাকে।
3. **Physics-First Pruning (খরচের আগেই বাতিল করা):**
   যেকোনো আইডিয়া ল্যাবে নেওয়ার আগে ৩টি **Fermi Sanity Check** করো: (১) **শক্তির হিসাব (Energy Budget — Joules/Watts)**, (২) **সময় ও গতির হিসাব (Latency/Throughput)**, এবং (৩) **খরচ ও স্কেল (Unit Economics — ৳/unit)**। কোনো আইডিয়া যদি শক্তির হিসাবেই ১০ গুণ কম পড়ে, তবে ১ টাকাও খরচ না করে সেটি বাদ দাও!

```mermaid
flowchart LR
    P["বাস্তব সমস্যা (Problem Definition)"] --> Z["Zwicky Morphological Box (কলাম ভাগ করে 50-500 কম্বিনেশন তৈরি)"]
    Z --> F["Fermi Estimation Filter (Energy, Cost, Speed Order-of-Magnitude যাচাই)"]
    F --> C{"পদার্থবিজ্ঞান ও বাজেটে টিকেছে?"}
    C -- "না (10x অবাস্তব)" --> X["দ্রুত বাতিল (৳০ খরচ!)"]
    C -- "হ্যাঁ (সম্ভাবনাময়)" --> M["MVP Prototype (ESP / CAD / Code দিয়ে হাতেকলমে প্রমাণ)"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

### ক) Fermi Estimation-এর Geometric Mean ও ত্রুটি কাটাকাটির গণিত
যদি কোনো অজানা পরিমাণের নিম্নসীমা $L$ এবং ঊর্ধ্বসীমা $U$ অনুমান করো (যেমন একটি সোলার প্যানেলের দৈনিক উৎপাদন $20\text{ Wh}$ থেকে $200\text{ Wh}$-এর মধ্যে), তবে অ্যারিথমেটিক গড় না নিয়ে **Geometric Mean** নেওয়া সবচেয়ে নিখুঁত:

$$\hat{x} = \sqrt{L \cdot U} = \sqrt{20 \times 200} \approx 63.2\text{ Wh}$$

আর $n$টি স্বাধীন ফ্যাক্টরের প্রতিটি যদি লগ-স্কেলে $\sigma$ স্ট্যান্ডার্ড ডেভিয়েশন ভুল করে, তবে গুণফলের লগ-ত্রুটি বাড়ে মাত্র $\sqrt{n}\,\sigma$ হারে ($n\,\sigma$ হারে নয়!)—এ কারণেই Fermi অনুমান এত বিস্ময়করভাবে সঠিক হয়।

### খ) বাস্তব উদাহরণ: গ্রাম্য সোলার `ESP` ফসল-রক্ষক যন্ত্রের Zwicky Box

| মাত্রা (Dimension) | বিকল্প ১ | বিকল্প ২ | বিকল্প ৩ | বিকল্প ৪ |
| :--- | :--- | :--- | :--- | :--- |
| **শক্তি উৎস (Power)** | সোলার + `LiFePO4` | হ্যান্ড-ক্র্যাঙ্ক | বায়োগ্যাস জেনারেটর | পয়েজো/কম্পন |
| **সেন্সর (Sensing)** | `ESP-CAM` (ভিশন) | `Ultrasonic` মাইক | `mmWave` রাডার | মাটির আর্দ্রতা/`pH` |
| **প্রতিক্রিয়া (Action)** | শব্দের সতর্কতা | স্বয়ংক্রিয় পাম্প | `LoRa` এসএমএস | মিনি-ড্রোন ফ্লাইট |
| **রক্ষণাবেক্ষণ (Ops)** | স্ব-পরিষ্কার আবরণ | মডুলার স্ন্যাপ-ফিট | রিমোট `OTA` আপডেট | কমিউনিটি শেয়ার্ড |

মোট সম্ভাব্য উদ্ভাবন = $4 \times 4 \times 4 \times 4 = 256$টি ইউনিক প্রোডাক্ট কনসেপ্ট!

### গ) কোড উদাহরণ: Python-এ স্বয়ংক্রিয় Zwicky Invention Generator + Fermi Energy/Cost Filter

```python
import itertools

# Zwicky Morphological Box: (নাম, খরচ টাকায়, গড় পাওয়ার ওয়াটে)
power_sources = [
    ("Solar_5W_LiFePO4", 1200, 5.0),
    ("Coin_Cell_CR2032", 50, 0.005),
    ("Small_Wind_10W", 2500, 10.0),
]
sensors = [
    ("Ultrasonic_Mic_ESP", 450, 0.4),
    ("ESP_CAM_Vision", 900, 1.5),
    ("Thermal_Camera", 6500, 1.2),
]
comms = [
    ("LoRa_Mesh", 600, 0.3),
    ("4G_Cellular", 1800, 2.0),
    ("Offline_Buzzer_LED", 100, 0.1),
]

BUDGET_LIMIT_BDT = 3000
viable_inventions = []

for (p_name, p_cost, p_watt), (s_name, s_cost, s_watt), (c_name, c_cost, c_watt) in itertools.product(
    power_sources, sensors, comms
):
    total_cost = p_cost + s_cost + c_cost
    total_load_watt = s_watt + c_watt
    # Fermi Energy Check: পাওয়ার সোর্সকে অন্তত ২ গুণ মার্জিনসহ লোড টানতে হবে (মেঘলা দিনের জন্য)
    if total_cost <= BUDGET_LIMIT_BDT and p_watt >= 2.0 * total_load_watt:
        viable_inventions.append((total_cost, p_watt / total_load_watt, f"{p_name} + {s_name} + {c_name}"))

viable_inventions.sort(key=lambda x: x[0])
print(f"মোট কম্বিনেশন: {len(power_sources)*len(sensors)*len(comms)} | Fermi ফিল্টার পাস করেছে: {len(viable_inventions)}টি\n")
for cost, margin, name in viable_inventions:
    print(f"৳{cost:4d} | Power Margin: {margin:5.1f}x | {name}")
```

### ঘ) Edge Cases ও Failure Modes
1. **Cross-Consistency Trap:** Zwicky Box-এ এমন কম্বিনেশন আসতে পারে যেগুলো পরস্পরবিরোধী (যেমন `Coin Cell Battery` + `4G Cellular`—যেটা আমাদের Fermi কোড সাথে সাথে বাদ দিয়েছে!)। তাই বড় Zwicky Box-এ সবসময় **Cross-Consistency Assessment (CCA)** দিয়ে অসম্ভব জোড়াগুলো প্রথমেই কেটে দিতে হয়।
2. **Correlated Bias in Fermi Estimation:** প্রতিটি ধাপে তুমি যদি "সবচেয়ে আশাবাদী" (Best-case) সংখ্যা ধরো, তবে ভুলগুলো কাটাকাটি না হয়ে একদিকেই গুণ হয়ে ১০০ গুণ ভুল ফলাফল দেবে! তাই প্রতি ধাপে সৎভাবে `Geometric Mean` ($\sqrt{L \cdot U}$) ব্যবহার করতে হবে।
3. **Analysis Paralysis:** ১০০টি আইডিয়া বানিয়ে বসে থাকলে কোনো আবিষ্কার হয় না! Zwicky + Fermi-র কাজ হলো **এক ঘণ্টার মধ্যে** সেরা ১–২টি আইডিয়া বেছে নিয়ে সরাসরি হাতেকলমে প্রোটোটাইপে ঝাঁপিয়ে পড়া।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | `Resource-Rich Corp` (বিশাল বাজেট ঢেলে পুরোনো ডিজাইন সামান্য উন্নত করে) বনাম `Polymath Inventor` (কম বাজেটে `Zwicky Box` দিয়ে অচেনা কম্বিনেশন খুঁজে `10x` সমাধান দেয়)। |
| **Dominant Strategy** | `Fast, Cheap Falsification`: `Fermi Estimation` দিয়ে ৯৫% দুর্বল আইডিয়া কাগজেই বাতিল করে কেবল পদার্থবিজ্ঞানে শক্তিশালী ৫% আইডিয়ায় সময় ও টাকা বিনিয়োগ করা। |
| **Red-Ocean / Exploitation Trap** | কোনো অঙ্ক না কষেই "আইডিয়াটা শুনতে দারুণ লাগছে" ভেবে ৬ মাস সময় ও লাখ টাকা নষ্ট করে পরে দেখা যে ব্যাটারি মাত্র ১০ মিনিট টিকবে! |
| **Second-Order Effects** | `Order-of-Magnitude Thinking` আয়ত্ত করলে তুমি যেকোনো নিউজ, স্টার্টআপ পিচ বা ভুয়া প্রযুক্তির দাবি ("১ কাপ পানিতে ১০০০ কিমি গাড়ি চলবে!") ৩০ সেকেন্ডেই ধরে ফেলতে পারবে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** মহাবিশ্বের প্রতিটি নিয়ম সূক্ষ্ম পরিমাপ ও ভারসাম্যের (**মিযান / পরিমিতি**) ওপর প্রতিষ্ঠিত। `Fermi Estimation` আমাদের শেখায় যে আবেগ বা অহংকার নয়, বরং সত্যিকারের পরিমাপ ও বাস্তবতার প্রতি শ্রদ্ধাশীল হওয়াই প্রকৃত জ্ঞানের লক্ষণ।
* **নৈতিক সীমারেখা (Red Lines):** নতুন উদ্ভাবনের কম্বিনেশন খোঁজার সময় কেবল "এটা কি বানানো সম্ভব ও লাভজনক?"—এই প্রশ্নই যথেষ্ট নয়; সাথে চতুর্থ ফিল্টার হিসেবে **Ethical Filter** বসাতে হবে: "এটি কি মানুষের কল্যাণ করবে, নাকি ক্ষতি বা প্রতারণার হাতিয়ার হবে?" যে আইডিয়া নৈতিক ফিল্টারে ফেল করে, তা যতই চমকপ্রদ হোক, সাথে সাথেই বাতিল করতে হবে।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যখন নতুন কোনো প্রজেক্ট বা ব্যবসার কথা ভাবি, তখন কি আমি নিজেকে খুশি করার জন্য বানানো অনুমান ধরি, নাকি সৎভাবে `Fermi` অঙ্ক কষে নিজের ভুল নিজেই ধরে ফেলি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** বিজ্ঞানী **Mendeleev**-এর **Periodic Table** ছিল আসলে রসায়নের একটি বিশাল `Morphological Box`! খালি ঘরগুলো দেখেই তিনি আবিষ্কারের আগেই বলে দিয়েছিলেন অনাবিষ্কৃত মৌলগুলোর (`Gallium`, `Germanium`) ভর ও ধর্ম কেমন হবে!
* **"What If?" চ্যালেঞ্জ:** বাংলাদেশের গ্রামাঞ্চলে বর্ষাকালে বিশুদ্ধ পানির সংকট সমাধানে তুমি একটি `3 × 3 × 3` **Zwicky Morphological Box** বানাও (কলাম: পানির উৎস, শোধন পদ্ধতি, শক্তির উৎস)। মোট ২৭টি কম্বিনেশন থেকে `Fermi` হিসাব করে সবচেয়ে কম খরচের (`< ৳1,500`) একটি মৌলিক সমাধান বের করো।

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও Feynman Test):**
   - **৳০ Fermi চ্যালেঞ্জ:** গুগল বা ক্যালকুলেটর ছাড়াই কাগজ-কলমে ৩ মিনিটে অনুমান করো—**তোমার পুরো জেলায় প্রতিদিন মোট কত কেজি চাল রান্না হয়?** (মানুষের সংখ্যা $\times$ প্রতিজনে দৈনিক চাল $\approx 0.4\text{ kg}$)। এরপর সরকারি জনসংখ্যার তথ্যের সাথে মিলিয়ে দেখো তোমার উত্তরটি আসল সংখ্যার ২–৩ গুণের ভেতর পড়েছে কি না! তারপর ৫ বছরের শিশুকে স্যান্ডউইচের গল্প দিয়ে `Morphological Box` বোঝাও।
2. **Level 2–3 (Builder / Engineer):**
   - উপরের Python স্ক্রিপ্টটি রান করো। এরপর এতে ৪র্থ একটি কলাম `Enclosure` (যেমন `3D_Printed_PETG`, `Recycled_PVC_Pipe`, `IP67_Aluminum`) এবং `Ethical_Score` যোগ করে তোমার নিজের একটি `ESP` প্রজেক্টের জন্য সেরা কম্বিনেশন খুঁজে বের করো।
3. **PhD+ (Research & Invention):**
   - Fritz Zwicky-এর মূল ধারণা (*"Discovery, Invention, Research through the Morphological Approach"*) এবং Enrico Fermi-এর `Dimensional Analysis` মিলিয়ে তোমার নিজের ১০ বছরের যেকোনো একটি গবেষণার লক্ষ্যকে `4 × 4` Morphological Box-এ সাজিয়ে তার ওপর ১-পৃষ্ঠার `Fermi Feasibility Memo` লেখো।

## ৯. নিজেকে যাচাই করার প্রশ্ন (Self-Check Questions)

1. একটি `Zwicky Morphological Box`-এ যদি ৫টি মাত্রা থাকে এবং প্রতিটিতে ৩টি করে বিকল্প থাকে, তবে মোট কয়টি সম্ভাব্য কম্বিনেশন তৈরি হবে?
2. `Fermi Estimation`-এ একটি অজানা সংখ্যার রেঞ্জ `10` থেকে `1000` হলে তার `Geometric Mean` কত হবে (এবং কেন এটি `Arithmetic Mean` `505`-এর চেয়ে ভালো)?
3. কোনো স্টার্টআপ দাবি করল যে তারা হাতঘড়ির সমান সোলার প্যানেল দিয়ে পুরো স্মার্টফোন ১ ঘণ্টায় চার্জ করে দেবে। সূর্যের আলো $\approx 1000\text{ W/m}^2$ এবং হাতঘড়ির ক্ষেত্রফল $\approx 0.001\text{ m}^2$ ধরে মাত্র ২ লাইনে `Fermi Estimation` দিয়ে প্রমাণ করো দাবিটি পদার্থবিজ্ঞান অনুযায়ী সত্য কি না!

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (৫ বছরের শিশুকে `Morphological Box` ও `Fermi Estimation` বোঝাতে পারি)।
- [ ] `Geometric Mean`, `Cross-Consistency Assessment` ও `Correlated Bias Failure Mode` বুঝেছি।
- [ ] `Game Theory` ও উদ্ভাবনের নৈতিক ফিল্টার বিশ্লেষণ করেছি।
- [ ] **Build-from-Scratch Challenge** (৳০ চালের হিসাব + Python `Zwicky + Fermi` কোড) সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 14: Red-Teaming, Pre-Mortems ও Anti-Fragile Research](../14-red-teaming-your-own-ideas-premortems-and-anti-fragile-research/lesson-14-red-teaming-your-own-ideas-premortems-and-anti-fragile-research.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 16 (আসছে)` |
