<img src="header.svg" alt="Thisha Sampath. AI/ML and full-stack engineer. VIT Chennai, class of 2028." width="100%">

<p align="center">
<a href="https://www.linkedin.com/in/thisha-sampath-38a15423b/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
<a href="mailto:thishasampath@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge" alt="Email"></a>
<a href="https://smart-tiruppur.vercel.app/map"><img src="https://img.shields.io/badge/Live_map_demo-0F766E?style=for-the-badge" alt="Live map demo"></a>
</p>

I train models, test whether they really work, and build the apps around them. So far that covers breast-ultrasound imaging, wheelchair navigation in simulation, molecule tracking and private browsing.

**Open to internships** in AI/ML, full-stack and backend engineering.

<p align="center"><img src="https://skillicons.dev/icons?i=py,ts,js,cpp,pytorch,sklearn,react,nextjs,nestjs,fastapi,threejs,postgres,redis,docker,githubactions&perline=15" alt="Python, TypeScript, JavaScript, C++, PyTorch, scikit-learn, React, Next.js, NestJS, FastAPI, Three.js, PostgreSQL, Redis, Docker, GitHub Actions"></p>

## Featured work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/THISHA-SAMPATH/Q-DendriTwin"><img src="https://raw.githubusercontent.com/THISHA-SAMPATH/Q-DendriTwin/main/docs/images/dashboard.jpg" alt="Q-DendriTwin dashboard with four modules" width="100%"></a>
<h3><a href="https://github.com/THISHA-SAMPATH/Q-DendriTwin">Q-DendriTwin: medical imaging AI</a></h3>
<p>A U-Net outlines breast lesions on ultrasound, and a dendritic neuron model explains each result as a rule. I tested it on <b>1,875 scans</b> from another dataset, where the overlap score fell from 0.72 to 0.58, and wrote up where it fails. Also includes simulated federated learning, a quantum kernel tested against classical ones, and a 3D view.</p>
<p><sub>PyTorch · ONNX · RDKit · PennyLane · FastAPI · React · Three.js</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/THISHA-SAMPATH/ChairGuide-AI-Wheelchair-Navigation-Assistant"><img src="https://raw.githubusercontent.com/THISHA-SAMPATH/ChairGuide-AI-Wheelchair-Navigation-Assistant/main/docs/hero_demo.png" alt="ChairGuide replaying a simulated wheelchair drive" width="100%"></a>
<h3><a href="https://github.com/THISHA-SAMPATH/ChairGuide-AI-Wheelchair-Navigation-Assistant">ChairGuide: robot navigation</a></h3>
<p>A copilot for power wheelchairs that maps the room, tracks people, plans a route and shares the steering. In 134 simulated drives it arrived in <b>84%</b>, against <b>46%</b> for the driver alone, and collisions fell from 54% to <b>1%</b>.</p>
<p><sub>Python · MuJoCo · A* planning · LiDAR mapping · scikit-learn · React</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/THISHA-SAMPATH/physics-informed-molecular-transport"><img src="https://raw.githubusercontent.com/THISHA-SAMPATH/physics-informed-molecular-transport/main/docs/figures/real_tracks_3d.gif" alt="Real molecule tracks rotating in 3D" width="100%"></a>
<h3><a href="https://github.com/THISHA-SAMPATH/physics-informed-molecular-transport">Is the difference real? Research tool</a></h3>
<p>Comparing molecules by counting every track gives false differences in <b>43 to 75%</b> of tests. One average per cell brings that to 4%. I measured it on public microscopy data and built a command-line tool that avoids it.</p>
<p><sub>Python · SciPy · PyTorch 1D CNN · random forest · hidden Markov models</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/THISHA-SAMPATH/redactron"><img src="https://raw.githubusercontent.com/THISHA-SAMPATH/redactron/main/docs/images/readme/hero.svg" alt="Redactron covering an email and a card number on a web page" width="100%"></a>
<h3><a href="https://github.com/THISHA-SAMPATH/redactron">Redactron: private browser assistant</a></h3>
<p>A Chrome extension that hides personal data, plans one step, and waits for your approval. I trained three transformer models to spot names and addresses, and shipped none because they missed the limits I had set. Its security tests must catch <b>158</b> planted bugs.</p>
<p><sub>JavaScript · Chrome MV3 · PyTorch · Hugging Face · ONNX · Playwright</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/THISHA-SAMPATH/smart-tiruppur"><img src="https://raw.githubusercontent.com/THISHA-SAMPATH/smart-tiruppur/main/docs/research/figures/fig-01-overview.png" alt="Smart Tiruppur map of the Noyyal river basin" width="100%"></a>
<h3><a href="https://github.com/THISHA-SAMPATH/smart-tiruppur">Smart Tiruppur: environmental digital twin</a></h3>
<p>Maps of the Noyyal river basin with flood, groundwater and pollution scenarios. The research part trains a pollution-source classifier on simulated data that says "not sure" when its sensors look faulty. <a href="https://smart-tiruppur.vercel.app/map">Open the map</a>.</p>
<p><sub>Next.js · TypeScript · PostgreSQL · MapLibre · scikit-learn</sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/THISHA-SAMPATH/vitverse">VITVerse: campus platform</a></h3>
<p>Clubs and events for a campus: seat booking with live updates, test payments, QR tickets and check-in, points, and separate access for students, clubs and faculty. Payments are checked on the server before a ticket is issued. <a href="https://vitverse-chi.vercel.app">Live demo</a>, which can take 30 seconds to wake up.</p>
<p><sub>Next.js · NestJS · PostgreSQL · Prisma · Socket.IO · Razorpay test mode</sub></p>
</td>
</tr>
</table>

## How I work

- **Start with a baseline.** A model has to beat a simple method before I use it. ChairGuide's neural network didn't clearly beat a simple rule, so I kept it out of the app.
- **Test on unseen data.** I tested my ultrasound model on 1,875 scans from a different dataset, and checked the training data for duplicates. 174 of its 780 images were extra copies.
- **Report what I find.** My READMEs give the limits and the results that didn't work, so anyone can check the numbers.

## AI and machine learning skills

| Area | What I have built | Where |
|---|---|---|
| **Computer vision** | U-Net segmentation, a small CNN, duplicate-image detection | [**Q-DendriTwin**](https://github.com/THISHA-SAMPATH/Q-DendriTwin) |
| **Language models** | Fine-tuned DistilBERT and Ettin to find names and addresses, local LLM explanations | [**Redactron**](https://github.com/THISHA-SAMPATH/redactron), [**CoreMind**](https://github.com/THISHA-SAMPATH/Coremind) |
| **Time series** | Masked 1D CNN, hidden Markov models, Isolation Forest, CUSUM | [**Molecular transport**](https://github.com/THISHA-SAMPATH/physics-informed-molecular-transport), [**CoreMind**](https://github.com/THISHA-SAMPATH/Coremind), [**PhytoSense++**](https://github.com/THISHA-SAMPATH/Phytosense-plus-plus) |
| **Robotics** | Mapping, scan matching, people tracking, A* planning, shared control | [**ChairGuide**](https://github.com/THISHA-SAMPATH/ChairGuide-AI-Wheelchair-Navigation-Assistant) |
| **Drug discovery** | RDKit fingerprints, scaffold splits, quantum and classical kernels | [**Q-DendriTwin**](https://github.com/THISHA-SAMPATH/Q-DendriTwin) |
| **Explainable and private AI** | Rule extraction, federated averaging, calibrated "not sure" answers | [**Q-DendriTwin**](https://github.com/THISHA-SAMPATH/Q-DendriTwin), [**Smart Tiruppur**](https://github.com/THISHA-SAMPATH/smart-tiruppur) |
| **Running models** | ONNX export, INT8 quantization, speed tests in the browser | [**Redactron**](https://github.com/THISHA-SAMPATH/redactron), [**Q-DendriTwin**](https://github.com/THISHA-SAMPATH/Q-DendriTwin) |
| **AI agents** | Multi-agent simulation, agent auditing, metadata agents | [**Startup Stress Tester**](https://github.com/THISHA-SAMPATH/startup-stress-tester), [**Aegis**](https://github.com/THISHA-SAMPATH/aegis-compliance-auditor), [**ForgetTrace**](https://github.com/THISHA-SAMPATH/forgettrace) |

## Engineering skills

| Area | Tools |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, C++, SQL |
| **Frontend** | React, Next.js, Angular, Tailwind CSS, Three.js, MapLibre |
| **Backend** | FastAPI, NestJS, Express, Socket.IO, JWT login |
| **Data** | PostgreSQL, Prisma, MongoDB, Redis, Supabase |
| **Hardware** | ESP32, sensors, RFID, serial communication |
| **Testing and delivery** | pytest, Vitest, Playwright, GitHub Actions, Docker, Vercel |

## More projects

| Project | What it does | Built with |
|---|---|---|
| [**PhytoSense++**](https://github.com/THISHA-SAMPATH/Phytosense-plus-plus) | A small device that learns one plant's normal electrical signal and spots changes. Team of three. | C++, ESP32-S3, Python |
| [**ForgetTrace**](https://github.com/THISHA-SAMPATH/forgettrace) | Follows one person's data through every table built from it, so a deletion request misses less. Made for the DataHub Agent Hackathon. | Python, DataHub, Supabase |
| [**Aegis**](https://github.com/THISHA-SAMPATH/aegis-compliance-auditor) | Checks whether an AI shopping agent bought what you asked for, or what paid it more. [Demo](https://aegis-compliance-auditor.vercel.app) | React, Claude API |
| [**CoreMind**](https://github.com/THISHA-SAMPATH/Coremind) | Finds unusual patterns in logs or spending, and explains them with a language model on your own computer. | scikit-learn, Ollama |
| [**Startup Stress Tester**](https://github.com/THISHA-SAMPATH/startup-stress-tester) | Three AI agents attack your startup idea as competitor, customer and analyst. [Demo](https://startup-stress-tester-olive.vercel.app) | Next.js, FastAPI, OpenRouter |
| [**WAYLO**](https://github.com/THISHA-SAMPATH/WAYLO) | The wheelchair project that led to ChairGuide. Made with a teammate for the NVIDIA x Nebius hackathon. | Python, FastAPI, React |
| [**FULE**](https://github.com/THISHA-SAMPATH/FULE-Futuristic-Use-of-Live-Entertainment) | Prototype safety app: send an SOS, and verified guardians nearby get a private alert. | React, Express, PostgreSQL, Redis |
| [**AppForge**](https://github.com/THISHA-SAMPATH/AppForge) | Turns a JSON file into a working database app. [Demo](https://app-forge-ten.vercel.app) | Next.js, TypeScript, Prisma |
| [**MPloyChek**](https://github.com/THISHA-SAMPATH/mploychek-intern-challenge) | Background-check portal with user roles and document tracking. | Angular, Express, MongoDB |
| [**RFID attendance**](https://github.com/THISHA-SAMPATH/RFID) | Tap a card, and your attendance lands in a Google Sheet. | ESP32, C++, Python |

## Activity

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=THISHA-SAMPATH&theme=github_dark" alt="GitHub contribution activity" width="100%">

Have an internship, a research idea or a question about one of these? [Email me](mailto:thishasampath@gmail.com).
