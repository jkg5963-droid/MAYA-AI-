# MAYA AI — JEET EDITION

यह एक शुरुआती PWA है: मोबाइल/डेस्कटॉप ब्राउज़र में चलेगी और iPhone पर Home Screen में जोड़ी जा सकती है।

## इसमें अभी क्या काम करता है
- हिंदी AI चैट (OpenAI Responses API के जरिए)
- ब्राउज़र में उपलब्ध हिंदी आवाज़ से जवाब बोलना
- समर्थित ब्राउज़र में speech-to-text
- YouTube search, Instagram खोलना
- ईमेल का mail-app draft बनाना
- नंबर डालकर पुष्टि के बाद फोन ऐप खोलना

## सुरक्षा और सीमाएँ
- OpenAI API key केवल Netlify server environment में रखें; `index.html` में कभी न डालें।
- यह starter Instagram/Gmail में लॉगिन नहीं करता और अपने-आप ईमेल नहीं भेजता।
- iOS Safari में voice input का सपोर्ट ब्राउज़र/डिवाइस के अनुसार बदल सकता है; न चले तो टाइप करें।
- ईमेल, कॉल और सोशल ऐप की कार्रवाई यूज़र खुद देखकर पुष्टि करता है।
- सार्वजनिक वेबसाइट बनाने से पहले authentication, rate limits, usage limits और privacy policy जोड़ें। बिना सुरक्षा के API endpoint सार्वजनिक न रखें।

## Deploy करने का आसान रास्ता
1. ZIP को unzip करें।
2. फ़ाइलें GitHub repository में upload करें।
3. Netlify में **Add new project → Import an existing project** चुनें और GitHub repository connect करें।
4. Netlify के **Project configuration → Environment variables** में `OPENAI_API_KEY` नाम से अपनी API key सेट करें। वैकल्पिक: `OPENAI_MODEL` = `gpt-5.5`।
5. Site redeploy करें। Netlify Functions में `/ .netlify/functions/chat` (बिना space) route deploy होगा।
6. अपनी Netlify site खोलें। iPhone Safari में Share → Add to Home Screen चुनें।

## OpenAI API key
API key केवल अपने अधिकृत account की API settings से बनाएं। API usage के शुल्क लागू हो सकते हैं। इसे किसी के साथ साझा न करें और chat में न भेजें।

## Local development
Node.js और Netlify CLI वाले कंप्यूटर पर:
```bash
npm install -g netlify-cli
netlify dev
```
फिर Netlify CLI के environment-variable setup से `OPENAI_API_KEY` उपलब्ध कराएं।

## अगला विकास चरण
Gmail के लिए सुरक्षित Google OAuth, Instagram के लिए केवल उपलब्ध आधिकारिक Meta APIs, और calendar/contacts के लिए अलग-अलग permission-based integrations चाहिए। हर external action से पहले स्पष्ट confirmation रखें।