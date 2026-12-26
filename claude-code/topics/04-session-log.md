# Session Log: क्रमवार हिसाब

**तारीख़:** 8–9 दिसंबर 2026 · **Tool:** Claude Code (cloud session)

---

### Step 1: Channels का analysis
**User ने माँगा:** Gaurav Katare और FING के channels की research करो। Gaurav Katare known चीज़ों पर interesting series बनाता है। FING detailed analysis करता है, जैसे "We Are Not Alone" के 3 episodes में aliens के सबूत और चौथे में reveal कि यह government की चाल थी। दोनों की खूबियाँ मिलाकर **The Shraman** के लिए कुछ बढ़िया बनाना है।

**Claude ने दिया:**
- Gaurav Katare का profile और formula (known topic + unknown angle + numbered series)।
- FING का formula (कई parts में चलने वाली कहानी, आख़िर में twist, दर्शक को भ्रम खुद महसूस होना)।
- The Shraman के लिए "3+1 जांच" format और brand line।
- पहले 6 topic ideas: वैमानिक शास्त्र, कुलधरा, रूपकुंड, गुमनामी बाबा, शांति देवी, कोहिनूर।
- Limitation बताई: YouTube और analytics sites network से block थीं, The Shraman का page नहीं मिला।

### Step 2: पहली बड़ी topic list
**User ने माँगा:** Known चीज़ों के पीछे की dark या अनजानी कहानी, जैसे cartoons, विलुप्त जानवर, मशहूर conspiracy theories। बेहतर से बेहतर ideas।

**Claude ने दिया:** Top 5 (TV ने झूठ बेचा, Titanic switch, Popeye, Pokémon Porygon, भारत का आख़िरी चीता), फिर categories (cartoons, जानवर, conspiracies, brands, Bollywood), scoring system और जिनसे बचना है।

**User feedback:** "वो TV वाला बहुत बढ़िया था, बाकी भी अच्छे लगे। अब deep down जाकर best topics ढूँढो।" ⭐

### Step 3: Deep research (Round 2)
**Claude ने किया:** 8 web searches से facts जाँचे।
**दिया:** "TV ने झूठ बेचा" का 6 episodes वाला season (Alternative 3, Opération Lune, Ghostwatch, Megalodon/Mermaids, Alien Autopsy, War of the Worlds), नंदा देवी, पुरुलिया, mass hysteria series, "Myth के अंदर Myth", सच निकली conspiracies, A-Tier list और launch का क्रम।

**User feedback:** "कुछ topics अच्छे लगे, पर ज़्यादातर थोड़े boring हैं, लोगों को interest नहीं आएगा।" 😴

### Step 4: Round 3 (feedback के बाद)
**Claude का विश्लेषण:** Round 2 के topics विदेशी, पुराने या भारत में अनसुने थे। नया नियम: दर्शक topic से पहले से जुड़ा हो।
**Claude ने किया:** 4 web searches (भूल भुलैया, बाबा वेंगा, Amityville/Enfield, Simpsons)।
**दिया:** Top 3 (Conjuring की असली कहानी, बाबा वेंगा का सच, Bollywood horror की असली कहानियाँ), फिर cartoon creators, "मरकर भी चैन नहीं", time travellers, Birds Aren't Real, "पूरे देश ने यकीन कर लिया", brands, Titanic का Jack। साथ में "मोहल्ले के 18 साल के लड़के" वाला test।

### Step 5: Session save
**User ने माँगा:** सब कुछ एक folder में अलग-अलग files में save करो: topics, planning, research, sources, process, channels।
**Claude ने किया:** यह `claude-code/topics/` folder बनाया, git branch पर push किया, और files download के लिए भी भेजीं।

### Step 6: Round 4 (16 दिसंबर 2026)
**User ने माँगा:** "Conjuring वाली series बहुत अच्छी थी, उससे बेहतर और interesting topics ढूँढो।"
**Claude ने किया:** 11 web searches (Stranger Things/Montauk, The Ring, Chucky/Robert, Hope Diamond, Exorcist, Slender Man, Tutankhamun, बहराइच, Ed Gein, Godzilla, Jaws)।
**दिया:** Horror films की असली कहानी Season 2, "श्राप जो बेचे गए", "Internet ने भूत बनाया", Monster films के पीछे असली त्रासदी, भेड़िया बनाम बहराइच। Files भी update कीं।

### Step 7: Round 5, पहचान वाले topics (16 दिसंबर 2026)
**User ने माँगा:** ऐसे topics जिनसे पहचान बने और लोग channel के addict हो जाएँ।
**Claude ने किया:** 6 web searches (Abagnale, नटवरलाल, परमाणु वैज्ञानिक, गुमनामी बाबा, 3I/ATLAS, Sobhraj)।
**दिया:** "दुनिया के सबसे बड़े ठग" flagship series, भारत के अनसुलझे राज़, 3I/ATLAS, दिमाग़ का खेल, survival stories, IC 814, साथ में पहचान और addiction की strategy (file 02, section 8)।

### Step 8: Channel analysis (26 दिसंबर 2026)
**User ने माँगा:** मेरे channel पर जो वीडियो चल रहे हैं, उन्हें analyze करके बताओ कि कैसे topics बनाऊँ।
**Claude ने किया:** environment में www.youtube.com और socialblade.com allow करवाए (user ने approve किया), @TheShraman के 43 वीडियो का public data निकाला। देखें `06-channel-analysis.md`।
**नतीजा:** Tumbbad (8.5K) और Osho (7.6K) जैसे "भारतीय कहानी + मशहूर फ़िल्म या नाम" वाले वीडियो चले। विदेशी cases, tech lectures और प्राचीन अटकलें नहीं चलीं।
