🍄 The Timid Mushroom

"The forest reveals itself only to those who move gently."

An interactive digital art installation exploring calm computing, patience, and non-intrusive human-computer interaction. Built entirely from scratch using pure Vanilla JavaScript, HTML5 Canvas, and the Web Audio API—without external frameworks or libraries.

🍃 Metaphor & Concept

"When I move my mouse gently, the mushrooms slowly emerge from the forest floor—like real woodland life becoming active when it no longer senses danger."

In contrast to conventional digital interfaces designed for high velocity, rapid clicks, and instant gratification, The Timid Mushroom investigates calm computing. The interactive canvas treats the ecosystem as a living, cautious entity:

Sustained Gentleness: Coaxes a sprawling bioluminescent colony out of the earth across multiple depth layers.

Rapid Motion & Sudden Proximity: Startles the flora, causing mushrooms to timidly retract back into the ground.

Harmony & Natural Renewal: Reaching full canopy harmony displays a quiet reflection before the forest automatically resets after 8 seconds, leaving the space fresh for the next visitor.

⚡ Interaction Pipeline

Every pointer movement flows through a 6-stage motion signal processing pipeline:

$$\text{Signal} \longrightarrow \text{Signal Processing} \longrightarrow \text{Threshold} \longrightarrow \text{Cooldown} \longrightarrow \text{Feedback} \longrightarrow \text{Character Reaction}$$

Signal: Real-time tracking of pointer coordinates ($x, y$), smoothed velocity ($\text{px/ms}$), and idle duration.

Signal Processing: Exponential moving average filter applied to instantaneous delta movements to eliminate input jitter.

Threshold: Evaluated against CALM_SPEED_THRESHOLD ($< 0.18\text{ px/ms}$) or FAST_SPEED_THRESHOLD ($> 0.55\text{ px/ms}$).

Cooldown: Requires continuous calm movement sustained over a $\sim 2.0\text{-second}$ window before advancing trust.

Feedback: Multi-layered visual changes (ground bulge, stem extension, cap unfolding, radial glow) coupled with procedural audio notes.

Character Reaction: The forest transitions through distinct emotional states, opening up new bloom stages across the entire floor width.

🎭 Forest Emotions & Progression Stages

Forest Emotion States

😨 Afraid: High-velocity pointer movement triggers timid retraction and darkens the ambient lighting.

👀 Watching: Motion has slowed; the forest observes quietly.

🤔 Curious: Small pioneer stems begin poking through the mossy soil.

🌿 Comfortable: Colonies expand and light up nearby vegetation.

✨ Trusting: Golden spores ascend into the night canopy as harmonic piano chords play.

Progression Stages

Stage

Ecosystem Development

Soundscape Elements

0

Dark, sleeping forest floor

Deep low-pass wind, gentle crickets

1

Pioneer stem emerges

Low triangle sprout pitch

2

Side clusters sprout

Rising synth tones

3

Full wide-area colony blooming

Mid-frequency harmonized chimes

4

Golden firefly spores drift upward

Soft pentatonic piano notes start

5

Central Ancient Mushroom blooms

High-register piano melody

6

Full Canopy Harmony Achieved

Warm ambient glow & narrative quote

Note: After 8 seconds in Stage 6, the forest plays a harmonic chime and automatically resets to Stage 0.

🛠️ Technical Highlights & Architecture

Zero External Dependencies: 100% native Web APIs—HTML5 Canvas 2D, Web Audio API, and CSS Custom Properties.

Procedural Sound Synthesizer: All sound effects (filtered wind noise, cricket chirps, periodic owl hoots, mushroom sprout pitch sweeps, retraction drops, and pentatonic piano chords) are dynamically synthesized in real-time via AudioContext.

Dynamic Whole-Area Spawning: Procedurally generates layered mushrooms across $100\%$ of the screen width in background, midground, and foreground depth planes.

Retraction Physics: Radial proximity and motion check (RETRACT_RADIUS = 160px) forces startled mushrooms to shrink back down into the dirt until calm is restored.

Developer Debug Panel: Press D or click the gear icon in the top header to toggle real-time diagnostics (FPS counter, velocity meters, cooldown timer, emotion readouts, and particle counts).

🎮 How to Experience

Launch: Open index.html in any modern web browser.

Audio Activation: Click "Step Into the Quiet Forest" to allow the browser audio context to initialize.

Interact:

Gentle Motion: Slowly drift your pointer across the bottom third of the screen to nurture growth.

Fast Motion: Sweep quickly near sprouted mushrooms to observe timid retraction physics.

Press D: Toggle the built-in Developer Debug Panel.

Top Controls: Toggle sound or open the inline project documentation modal.

📁 Project Structure

The-Timid-Mushroom/
├── index.html              # Self-contained application (Canvas, Audio Synth, UI & CSS)
└── README.md               # Project overview and interaction design documentation


💻 Local Setup & GitHub Pages Deployment

No node modules, package managers, or build steps required.

Local Development

Clone the repository:

git clone https://github.com/your-username/Timid-Mushroom.git

https://abirknows.github.io/Timid-Musroom/

Open index.html directly in your browser or run via any local web server (e.g., Live Server in VS Code).

Deploying to GitHub Pages

Push the repository to GitHub.

Go to Settings > Pages.

Under Build and deployment, set Source to Deploy from a branch and select main / / (root).

Save. Your installation will be live in a few moments!

📄 License

This project is open-source under the MIT License.

🎨 Credits & Context

Created as a university Interaction Design portfolio piece exploring calm computing, motion signal processing, and procedural audio synthesis.
