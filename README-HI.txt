FREE AI VIDEO STUDIO — Hindi guide
===================================

Yeh ZIP ek mobile-friendly video-planning website hai.
Topic likhne par yeh:
- 6, 8, 10 ya 12 scene ka storyboard banata hai
- Har scene ke liye Hindi voiceover draft deta hai
- Har scene ke liye detailed English cinematic video prompt deta hai
- 9:16 Shorts ya 16:9 long-video format select karne deta hai
- Prompts copy karne deta hai

IMPORTANT LIMITATION:
Yeh starter ZIP khud se photorealistic AI video clips generate nahi karta. Actual video generation ke liye alag AI video service/model chahiye; free tiers ke credits, watermark aur limits badal sakte hain. Is ZIP mein koi paid API key ya secret key nahi hai. Scene plan abhi template-based hai, connected LLM nahi.

PC par:
1. ZIP extract karo.
2. Node.js LTS install karo: https://nodejs.org/
3. Project folder mein terminal kholo.
4. npm install
5. npm run dev
6. Terminal mein diya localhost URL browser mein kholo.

Production build:
npm run build
Output `dist` folder mein aayega. Netlify par GitHub repository connect karke:
Build command: npm run build
Publish directory: dist

Android:
Android par code edit/build karne ke bajay GitHub + Netlify deployment aasaan rahega. Project ko GitHub repository mein upload karo, Netlify se import karo aur upar ke build settings do.

Use:
Topic type karo > Generate my video plan > har scene ka prompt copy karo > chosen AI video tool mein visual banao > clips ko video editor mein assemble karo.
