# Lesson 18: Optoelectronics, Photodiodes, LEDs, Solar Cells ও Laser Diodes — আলো কীভাবে বিদ্যুতে এবং বিদ্যুৎ কীভাবে নিখুঁত আলোতে রূপান্তরিত হয়? (Optoelectronics, Bandgap Physics & Photodiode Circuits)

> **এক লাইনের মূল কথা:** এই অধ্যায় শেষ করলে তুমি বুঝতে পারবে কীভাবে একই সেমিকন্ডাক্টর **P-N Junction** একদিকে বিদ্যুৎ দিলে **LED বা Laser** হয়ে আলো ছড়ায়, আর উল্টো দিকে আলো পড়লে **Photodiode বা Solar Cell** হয়ে বিদ্যুৎ তৈরি করে, কীভাবে **Bandgap ($E_g$)** আলোর রঙ নির্ধারণ করে, এবং কীভাবে **ESP**-এর সাথে নিরাপদে LED ও Photodiode Transimpedance Amplifier (TIA) সার্কিট ডিজাইন করতে হয়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-06-Electronics-Fundamentals` |
| **Difficulty Tier** | `Level 1: Foundation -> Level 3: Engineer -> PhD+` |
| **আনুমানিক সময়** | `৫০ মিনিট পড়া + ৩০ মিনিট IR ক্যামেরা এক্সপেরিমেন্ট` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 03: Diode, LED ও MOSFET](../02-semiconductors-and-switching/lesson-03-diode-led-and-mosfet-electronic-switch.md), [Lesson 07: Op-Amp ও RC Filter](../06-analog-signals-and-opamps/lesson-07-op-amp-comparator-rc-filter-and-signal-conditioning.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-03-Core-Science`, `Part-07-PCB-and-Embedded`, `Part-16-Applied-AI-Vision-Edge` |
| **Audio / Visual লিংক** | [lesson-18-audio-script.txt](lesson-18-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** তোমার টিভির রিমোটের সামনে যে ছোট্ট বাল্বটা আছে, বাটন চাপলে খালি চোখে কোনো আলো দেখা যায় না—অথচ তোমার মোবাইলের ক্যামেরা ধরলেই সেটা উজ্জ্বল বেগুনি-সাদা আলো হয়ে জ্বলজ্বল করে! আবার একটি সাধারণ **লাল LED** $1.8\text{ V}$-এ জ্বলে, কিন্তু **নীল বা সাদা LED** জ্বালাতে লাগে $3.0\text{–}3.3\text{ V}$—কেন? আর জানো কি, একটি সাধারণ LED-র ওপর তীব্র টর্চলাইট ফেললে সেটি নিজেই ছোট্ট **Solar Cell**-এর মতো ভোল্টেজ তৈরি করে!
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই মনে করেন, লাল, সবুজ আর নীল LED-র ভেতর একই সাদা বাল্ব থাকে আর ওপরে শুধু রঙিন প্লাস্টিকের ঢাকনা দেওয়া থাকে! এটি সম্পূর্ণ ভুল। LED-র প্লাস্টিক স্বচ্ছ হলেও ভেতরের সেমিকন্ডাক্টর ক্রিস্টালের **Bandgap Energy ($E_g$)** সরাসরি নির্ধারণ করে কত তরঙ্গদৈর্ঘ্যের (রঙের) ফোটন বের হবে। আর সাদা LED আসলে একটি **নীল LED**, যার ওপর হলুদ **Phosphor** প্রলেপ দেওয়া থাকে!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** মনে করো একটা দুই-তলা সিঁড়ি আছে। তুমি যদি ওপরের তলা থেকে একটা বল নিচে ফেলে দাও, তবে বলটা মাটিতে পড়ে "ঠাস!" করে একটা শব্দ (শক্তি) তৈরি করবে। সিঁড়ি যত উঁচু হবে, শব্দ তত তীব্র হবে। **LED**-র ভেতরে ইলেকট্রন যখন উঁচু শক্তিস্তর (Conduction Band) থেকে নিচু শক্তিস্তরে (Valence Band) লাফ দেয়, তখন শব্দের বদলে এক কণা আলো (**Photon**) বের হয়! ছোট লাফে বের হয় লাল বা অদৃশ্য ইনফ্রারেড আলো, আর বড় লাফে বের হয় নীল আলো! এবার ঠিক উল্টোটা ভাবো: বাইরে থেকে আলোর কণা এসে নিচের তলার ইলেকট্রনকে ধাক্কা দিয়ে ওপরের তলায় তুলে দিলে বিদ্যুৎ তৈরি হয়—এটাই হলো **Photodiode** আর **Solar Cell**!
* **Mentor / Parent Read-Aloud Script:**
  > "চলো একটা জাদু দেখি! টিভির রিমোটটা মোবাইলের ক্যামেরার সামনে ধরে একটা বাটন চাপো। দেখছ, আমাদের চোখ যে আলো দেখতে পায় না, মোবাইলের ক্যামেরা সেটা ঠিকই ধরে ফেলছে! কারণ ক্যামেরার ভেতর লাখ লাখ ক্ষুদ্র আলোর সেন্সর আছে, যারা আলোকে বিদ্যুতে বদলে ছবি বানায়।"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Electroluminescence ও Bandgap):** যখন একটি Direct-Bandgap সেমিকন্ডাক্টর (যেমন `GaAs`, `GaN`, `InGaN`) P-N Junction-এ Forward Bias দেওয়া হয়, তখন ইলেকট্রন ও হোল মিলিত (Recombine) হয়ে ঠিক Bandgap Energy ($E_g$)-র সমান শক্তির ফোটন ছাড়ে। যেহেতু নীল আলোর ফোটনের শক্তি লাল আলোর চেয়ে বেশি, তাই নীল LED-র Forward Voltage ($V_f \approx 3.1\text{ V}$) লাল LED-র ($V_f \approx 1.9\text{ V}$) চেয়ে বেশি হয়।
2. **মৌলিক নিয়ম ২ (LED বনাম Laser Diode):** LED-তে ফোটনগুলো এলোমেলো দিকে ও ভিন্ন দশায় বের হয় (**Spontaneous Emission**)। কিন্তু **Laser Diode**-এ দুই পাশে দুটি আয়না (Optical Cavity) থাকে, যা ফোটনগুলোকে বারবার প্রতিফলিত করে একদম একই তরঙ্গদৈর্ঘ্য ও একই দশায় (**Stimulated Emission / Coherent Light**) সরু রশ্মি হিসেবে বের করে—যে কারণে Fiber Optics ও LiDAR-এ Laser ব্যবহৃত হয়।
3. **কারণ ও ফলাফল (Cause & Effect — Photodiode ও Transimpedance Amplifier):** Photodiode-এ আলো পড়লে তার ভেতর দিয়ে ক্ষুদ্র কারেন্ট ($I_p$, মাইক্রোঅ্যাম্পিয়ার) প্রবাহিত হয়। এই ক্ষুদ্র কারেন্টকে **ESP**-এর ADC দিয়ে পড়ার মতো ভোল্টেজে রূপান্তর করতে একটি Op-Amp ভিত্তিক **Transimpedance Amplifier (TIA)** ব্যবহার করা হয় ($V_{\text{out}} = I_p \cdot R_f$)।

```mermaid
flowchart LR
    A["বিদ্যুৎ (Forward Current)"] --> B["Direct-Bandgap P-N Junction (LED / Laser)"]
    B --> C["ফোটন নিঃসরণ (রঙ = 1240 / Eg nm)"]
    C --> D["অপটিক্যাল মাধ্যম (বাতাস / Fiber Optic)"]
    D --> E["Photodiode / Solar Cell (Reverse বা Zero Bias)"]
    E --> F["Photocurrent (Ip) -> TIA Op-Amp -> ESP ADC"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র (Bandgap-Wavelength, LED Resistor ও TIA):**
  ১. **Bandgap ($E_g$, eV এককে) থেকে আলোর তরঙ্গদৈর্ঘ্য ($\lambda$, nm এককে):**
  $$E_g = \frac{hc}{\lambda} \implies \lambda\text{ (nm)} \approx \frac{1240}{E_g\text{ (eV)}}$$
  ২. **LED কারেন্ট-লিমিটিং রেজিস্টর (ESP `3.3V GPIO`-র জন্য):**
  $$R = \frac{V_{\text{supply}} - V_f}{I_f}, \quad P_R = I_f^2 R$$
  ৩. **Photodiode Transimpedance Amplifier (TIA) আউটপুট ভোল্টেজ:**
  $$V_{\text{out}} = I_{\text{photo}} \cdot R_f, \quad \text{যেখানে } I_{\text{photo}} = \mathcal{R} \cdot P_{\text{optical}}$$
  (সিলিকন ফটোডায়োডের Responsivity $\mathcal{R} \approx 0.5\text{–}0.6\text{ A/W}$ near $850\text{ nm}$)।

### প্রধান Optoelectronic ডিভাইসগুলোর তুলনা

| ডিভাইস | কাজ | Bias মোড | গতি (Bandwidth) | বাস্তব ব্যবহার |
| :--- | :--- | :--- | :--- | :--- |
| **LED** | বিদ্যুৎ $\to$ আলো | Forward Bias | $\sim 10\text{–}100\text{ MHz}$ | ইন্ডিকেটর, লাইটিং, IR রিমোট, ডিসপ্লে |
| **Laser Diode** | বিদ্যুৎ $\to$ Coherent আলো | Forward Bias (Threshold-এর ওপরে) | $\sim 1\text{–}40\text{ GHz}$ | Fiber Optic ইন্টারনেট, LiDAR, বারকোড |
| **Photodiode** | আলো $\to$ দ্রুত কারেন্ট | Reverse Bias (Photoconductive) | $\sim 10\text{ MHz–}10\text{ GHz}$ | Fiber Receiver, Pulse Oximeter, IR সেন্সর |
| **Solar Cell** | আলো $\to$ পাওয়ার | Zero Bias (Photovoltaic) | DC (ধীর) | সোলার প্যানেল, অফ-গ্রিড ESP স্টেশন |
| **LDR (Photoresistor)** | আলো $\to$ রোধ পরিবর্তন | কোনো পোলারিটি নেই | খুব ধীর ($\sim 10\text{–}50\text{ ms}$) | সস্তা অটো স্ট্রিটলাইট (ক্যাডমিয়াম বিষাক্ত) |

* **কোড / সিমুলেশন (Python-এ Bandgap-to-Color, ESP LED রেজিস্টর ও Photodiode TIA ডিজাইন):**

```python
def bandgap_to_wavelength_nm(eg_ev: float) -> float:
    """সেমিকন্ডাক্টর Bandgap (eV) থেকে নিঃসৃত আলোর তরঙ্গদৈর্ঘ্য (nm) হিসাব করে।"""
    return 1239.84 / eg_ev

def esp_led_resistor(v_supply: float, v_forward: float, i_ma: float):
    """ESP GPIO-র জন্য নিরাপদ LED রেজিস্টর ও পাওয়ার অপচয় বের করে।"""
    if v_supply <= v_forward:
        return None, 0.0
    i_amp = i_ma / 1000.0
    r_ohm = (v_supply - v_forward) / i_amp
    p_mw = (i_amp ** 2) * r_ohm * 1000.0
    return r_ohm, p_mw

def photodiode_tia_output(optical_power_uw: float, responsivity_a_w: float, rf_kohm: float) -> float:
    """Photodiode-এ পড়া আলোর পাওয়ার (uW) থেকে TIA আউটপুট ভোল্টেজ (V) হিসাব করে।"""
    i_photo_a = (optical_power_uw * 1e-6) * responsivity_a_w
    return i_photo_a * (rf_kohm * 1e3)

materials = [
    ("IR Remote (GaAs)", 1.32),
    ("Red LED (AlGaAs)", 1.90),
    ("Green LED (InGaN)", 2.34),
    ("Blue LED (GaN)", 2.75),
]
print("--- Bandgap থেকে আলোর তরঙ্গদৈর্ঘ্য ---")
for name, eg in materials:
    print(f"{name:20s}: Eg = {eg:.2f} eV -> lambda = {bandgap_to_wavelength_nm(eg):.1f} nm")

r_red, p_red = esp_led_resistor(3.3, 1.9, 10.0)
print(f"\nESP 3.3V-এ Red LED (10 mA): রেজিস্টর = {r_red:.1f} Ohm (স্ট্যান্ডার্ড 150 Ohm), পাওয়ার = {p_red:.1f} mW")

v_tia = photodiode_tia_output(optical_power_uw=50.0, responsivity_a_w=0.55, rf_kohm=100.0)
print(f"Photodiode TIA আউটপুট (50 uW আলো, Rf=100 kOhm): {v_tia:.3f} V (ESP ADC-তে পড়ার উপযোগী!)")
```

* **যাচাইকৃত আউটপুট:**
  * `IR Remote (GaAs)    : Eg = 1.32 eV -> lambda = 939.3 nm`
  * `Red LED (AlGaAs)    : Eg = 1.90 eV -> lambda = 652.5 nm`
  * `Green LED (InGaN)   : Eg = 2.34 eV -> lambda = 529.8 nm`
  * `Blue LED (GaN)      : Eg = 2.75 eV -> lambda = 450.9 nm`
  * `ESP 3.3V-এ Red LED (10 mA): রেজিস্টর = 140.0 Ohm (স্ট্যান্ডার্ড 150 Ohm), পাওয়ার = 14.0 mW`
  * `Photodiode TIA আউটপুট (50 uW আলো, Rf=100 kOhm): 2.750 V (ESP ADC-তে পড়ার উপযোগী!)`

* **Edge Cases ও Failure Modes:**
  1. **রেজিস্টর ছাড়া LED লাগানো (Thermal Runaway):** LED-র কারেন্ট ভোল্টেজের সাথে এক্সপোনেনশিয়ালি বাড়ে। রেজিস্টর না দিলে সামান্য বাড়তি ভোল্টেজেই কারেন্ট আকাশছোঁয়া হয়ে LED এবং **ESP GPIO পিন** মুহূর্তেই পুড়ে যাবে!
  2. **TIA Oscillation (Phase Margin Loss):** Photodiode-এর নিজস্ব Junction Capacitance ($C_j$) এবং বড় Feedback Resistor ($R_f$) মিলে Op-Amp-কে অসিলেট করাতে পারে। তাই $R_f$-এর সমান্তরালে একটি ছোট Compensation Capacitor ($C_f$, কয়েক পিকোফ্যারাড) দেওয়া বাধ্যতামূলক।
  3. **Laser Eye Safety:** অদৃশ্য IR Laser ($850\text{–}980\text{ nm}$) সবচেয়ে বিপজ্জনক—কারণ চোখ এর আলো দেখতে না পাওয়ায় পলক ফেলে না, ফলে রেটিনা স্থায়ীভাবে পুড়ে যেতে পারে।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | সস্তা বাল্ব নির্মাতা (কম দামের জন্য নিম্নমানের LED ড্রাইভার ও হিটসিঙ্ক দেয়) বনাম দীর্ঘমেয়াদী ব্র্যান্ড (সঠিক Constant-Current Driver ও থার্মাল ডিজাইন দেয়)। |
| **Dominant Strategy** | **Constant-Current Drive + সঠিক হিটসিঙ্ক:** LED-র আয়ু ৫০,০০০ ঘণ্টা, কিন্তু অতিরিক্ত তাপে ($T_j > 100^\circ\text{C}$) তা ৫০০ ঘণ্টাতেই নষ্ট হয়। |
| **Red-Ocean / Exploitation Trap** | বাজারে "১০০ ওয়াট" লেখা সস্তা LED বাল্ব আসলে ভেতরে ১৫–২০ ওয়াট টানে এবং দুর্বল ক্যাপাসিটরের কারণে ৩ মাসেই ফিউজ হয়ে যায়। |
| **Second-Order Effects** | ১৯৯০-এর দশকে Shuji Nakamura-র **নীল LED (GaN)** আবিষ্কারের ফলেই আজ সাদা LED বাল্ব সম্ভব হয়েছে—যা বিশ্বজুড়ে আলোর বিদ্যুৎ খরচ প্রায় ৮০% কমিয়ে দিয়েছে (২০১৪ সালের নোবেল পুরস্কার)! |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** আলোকে বিদ্যুতে আর বিদ্যুৎকে আলোতে রূপান্তর করার এই নিখুঁত কোয়ান্টাম নিয়ম আমাদের মনে করিয়ে দেয় মহাবিশ্বের প্রতিটি কণা কতটা সুশৃঙ্খল। নীল LED আবিষ্কার করতে গিয়ে বিজ্ঞানীরা দশকের পর দশক ব্যর্থ হয়েও হাল ছাড়েননি—এই ধৈর্য (**সবর ও ইহসান**) পুরো মানবজাতিকে উপকৃত করেছে।
* **নৈতিক সীমারেখা (Red Lines):** চোখের দিকে কখনো লেজার পয়েন্টার তাক করা (বিশেষ করে ড্রাইভার বা বিমানের পাইলটের দিকে) মারাত্মক অপরাধ ও মানুষের স্থায়ী ক্ষতির কারণ। এছাড়া পরিবেশ-ক্ষতিকর ক্যাডমিয়ামযুক্ত LDR-এর বদলে নিরাপদ Silicon Photodiode ব্যবহার করা দায়িত্বশীল ইঞ্জিনিয়ারিং।
* **আত্মমূল্যায়ন প্রশ্ন:** "আমার ডিজাইন করা ইলেকট্রনিক প্রজেক্টে কি আমি ব্যবহারকারীর চোখের নিরাপত্তা ও পণ্যের দীর্ঘস্থায়িত্ব নিশ্চিত করছি, নাকি শুধু সস্তায় কাজ সারছি?"

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** হাসপাতালের **Pulse Oximeter** (আঙুলে লাগিয়ে রক্তে অক্সিজেন মাপার যন্ত্র) হলো Optoelectronics-এর জাদু! এতে একটি লাল LED ($660\text{ nm}$) এবং একটি IR LED ($940\text{ nm}$) পর্যায়ক্রমে আঙুলের ভেতর আলো পাঠায়, আর অন্য পাশে একটি Photodiode মেপে দেখে অক্সিজেনযুক্ত হিমোগ্লোবিন কতটুকু আলো শোষণ করল—তা থেকেই বিনা রক্তপাতে $\text{SpO}_2$ ও হৃৎস্পন্দন বেরিয়ে আসে!
* **"What If?" চ্যালেঞ্জ:** ধরো তোমার কাছে Wi-Fi ছাড়াই দুটি **ESP** বোর্ডের মধ্যে ঘরের ভেতর গোপন ডেটা পাঠাতে হবে। তুমি কীভাবে একটি সস্তা LED আর একটি Photodiode দিয়ে নিজের হাতে **Li-Fi (Light Fidelity)** অপটিক্যাল কমিউনিকেশন লিংক বানাবে?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও `Feynman Test`):**
   * **অদৃশ্য ইনফ্রারেড আলো দেখা:** তোমার স্মার্টফোনের ক্যামেরা (ফ্রন্ট ক্যামেরা হলে আরও ভালো, কারণ এতে IR Filter দুর্বল থাকে) চালু করো। এবার টিভি বা AC-র রিমোটের সামনের ছোট্ট বাল্বটা ক্যামেরার দিকে ধরে যেকোনো বাটন চাপো! খালি চোখে কিছুই দেখা যাবে না, কিন্তু ফোনের স্ক্রিনে ৯৪০ ন্যানোমিটারের ইনফ্রারেড LED ঝলমল করে জ্বলতে দেখবে—কারণ ক্যামেরার সিলিকন ফটোডায়োড সেন্সর IR ফোটন ধরতে পারে!
   * **Feynman Test:** কাউকে ২ মিনিটে বোঝাও—"কেন লাল LED-র চেয়ে নীল LED জ্বালাতে বেশি ভোল্টেজ লাগে?"
2. **Level 2–3 (Builder / Engineer):** একটি **ESP** বোর্ডে `3.3V GPIO` থেকে একটি লাল LED (`150 Ohm` রেজিস্টরসহ) ও একটি সস্তা Photodiode দিয়ে ১ মিটার দূরত্বের **Optical Morse Code Receiver** তৈরি করো।
3. **PhD+ (Research & Invention):** **Avalanche Photodiode (APD)** কীভাবে উচ্চ Reverse Bias-এ Impact Ionization ব্যবহার করে একক ফোটন (Single Photon) পর্যন্ত শনাক্ত করতে পারে এবং আধুনিক **LiDAR** সিস্টেমে এর Noise Equivalent Power (NEP) কীভাবে হিসাব করা হয় তা বিশ্লেষণ করো।

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. **প্রশ্ন ১:** যদি কোনো LED-র Bandgap Energy $E_g = 2.0\text{ eV}$ হয়, তবে তা থেকে প্রায় কত তরঙ্গদৈর্ঘ্যের আলো বের হবে?
   <details><summary>উত্তর দেখো</summary>$\lambda \approx \frac{1240}{2.0} = 620\text{ nm}$ (কমলা-লাল আলো)।</details>

2. **প্রশ্ন ২:** ESP-এর `3.3V GPIO` পিনে রেজিস্টর ছাড়া সরাসরি একটি `1.9V` লাল LED লাগালে কী হবে?
   <details><summary>উত্তর দেখো</summary>অতিরিক্ত কারেন্ট প্রবাহিত হয়ে LED এবং ESP-এর GPIO পিন উভয়ই নষ্ট বা পুড়ে যেতে পারে। তাই অন্তত $150\text{–}220\,\Omega$ কারেন্ট-লিমিটিং রেজিস্টর লাগানো বাধ্যতামূলক।</details>

3. **প্রশ্ন ৩:** Photodiode-এর সাথে Op-Amp Transimpedance Amplifier (TIA) ব্যবহার করা হয় কেন?
   <details><summary>উত্তর দেখো</summary>কারণ Photodiode অত্যন্ত ক্ষুদ্র কারেন্ট (মাইক্রোঅ্যাম্পিয়ার) তৈরি করে; TIA সেই ক্ষুদ্র কারেন্টকে নয়েজ ছাড়াই সুনির্দিষ্ট ভোল্টেজে ($V_{\text{out}} = I_p R_f$) রূপান্তর করে যাতে ESP-এর ADC সহজেই পড়তে পারে।</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (Bandgap, LED বনাম Photodiode-এর মূল নীতি সহজ বাংলায় বোঝাতে পারি)।
- [ ] `Bandgap-to-Wavelength` সূত্র, `LED Resistor` ও `TIA` সার্কিট ডিজাইন বুঝেছি।
- [ ] `LED`, `Laser Diode`, `Photodiode`, `Solar Cell` ও `LDR`-এর পার্থক্য আয়ত্ত করেছি।
- [ ] **মোবাইল ক্যামেরায় টিভি রিমোটের ৳০ IR এক্সপেরিমেন্ট** সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 17: Audio Electronics ও Class-D Amplifier](../16-audio-electronics-class-d-amplifiers-and-speakers/lesson-17-audio-electronics-class-ab-vs-class-d-amplifiers-and-speakers.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 19 (আসছে)` |
