# 🌐 How a Browser Loads a URL — Interactive Explainer

An interactive, step-by-step animated web application that visualizes what happens in the few hundred milliseconds between typing a URL in your browser and seeing a rendered webpage on your screen.

Designed as a zero-dependency, single-file educational tool for developers, students, and system design interview prep.

# ✨ Features

5-Stage Animated Lifecycle: Watch packets travel across the network from your browser to the DNS resolver and origin server.

Interactive Address Bar: Type any custom URL (e.g., https://github.com/your-handle) and hit Launch to dynamically update the URL tokens, simulated IP address, DNS records, HTTP headers, and mini-browser preview.

Under-the-Hood Inspector: Inspect realistic, jargon-decoded outputs at every stage—including parsed URL JSON, DNS A-records, TCP/TLS 1.3 handshake traces, HTTP/2 headers, and the DOM/CSSOM Render Tree.

Full Playback Controls: Auto-play through the entire flow, pause at any moment, click directly on timeline steps, or navigate with keyboard shortcuts.

Zero Build Step: Everything (HTML, Tailwind CSS via CDN, SVG animations, and Vanilla JavaScript) lives in a single .html file.

# 🧭 The 5 Stages Covered

URL Parsing — Dissects the address into protocol (https), domain, and resource path.

DNS Lookup — Queries a DNS resolver to translate the human-readable domain into an IP address.

TCP & TLS Handshake — Establishes a reliable TCP 3-way connection (SYN → SYN-ACK → ACK) and negotiates TLS 1.3 encryption keys.

HTTP Request & Response — Sends an HTTP GET request over the secure tunnel and streams back a 200 OK HTML/CSS/JS payload.

Critical Rendering Path — Parses raw bytes into DOM & CSSOM trees, calculates layout, and paints the interactive webpage to the screen.
