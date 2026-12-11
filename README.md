<img width="1200" height="400" alt="banner" src="https://github.com/user-attachments/assets/4d3cb1ee-f5ac-48f4-a5a0-ccd6c09ea09c" />
<!-- ================= HEADER ================= -->

<p align="center">
  <img src=<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="400" viewBox="0 0 1200 400" role="img" aria-label="REYN. Full Stack Developer and IT Student" xmlns:c2pa="http://c2pa.org/manifest">
  <defs>
    <!-- chrome gradient for the title -->
    <linearGradient id="chrome" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#FFFFFF"/>
      <stop offset="0.42" stop-color="#BDBDBD"/>
      <stop offset="0.5" stop-color="#5E5E5E"/>
      <stop offset="0.58" stop-color="#9A9A9A"/>
      <stop offset="0.8" stop-color="#E6E6E6"/>
      <stop offset="1" stop-color="#7A7A7A"/>
    </linearGradient>

    <!-- light sweep across the title -->
    <linearGradient id="sweep" gradientUnits="userSpaceOnUse" x1="-300" y1="0" x2="-100" y2="0">
      <stop offset="0" stop-color="#FFFFFF" stop-opacity="0"/>
      <stop offset="0.5" stop-color="#FFFFFF" stop-opacity="0.95"/>
      <stop offset="1" stop-color="#FFFFFF" stop-opacity="0"/>
      <animateTransform attributeName="gradientTransform" type="translate" values="0 0; 1500 0; 1500 0" keyTimes="0;0.35;1" dur="6s" repeatCount="indefinite"/>
    </linearGradient>

    <!-- background glow + vignette -->
    <radialGradient id="glow" cx="50%" cy="52%" r="55%">
      <stop offset="0" stop-color="#2A2A2A"/>
      <stop offset="0.55" stop-color="#101010"/>
      <stop offset="1" stop-color="#030303"/>
    </radialGradient>
    <radialGradient id="vignette" cx="50%" cy="50%" r="75%">
      <stop offset="0.45" stop-color="#000" stop-opacity="0"/>
      <stop offset="1" stop-color="#000" stop-opacity="0.85"/>
    </radialGradient>

    <!-- code fades out toward the center -->
    <linearGradient id="codeFade" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="#fff"/>
      <stop offset="0.2" stop-color="#fff"/>
      <stop offset="0.34" stop-color="#000"/>
      <stop offset="0.66" stop-color="#000"/>
      <stop offset="0.8" stop-color="#fff"/>
      <stop offset="1" stop-color="#fff"/>
    </linearGradient>
    <mask id="codeMask">
      <rect width="1200" height="400" fill="url(#codeFade)"/>
    </mask>

    <!-- chrome line for bars and dividers -->
    <linearGradient id="chromeLine" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="#0D0D0D"/>
      <stop offset="0.5" stop-color="#D8D8D8"/>
      <stop offset="1" stop-color="#0D0D0D"/>
    </linearGradient>

    <!-- film grain -->
    <filter id="grain" x="0" y="0" width="100%" height="100%">
      <feTurbulence type="fractalNoise" baseFrequency="0.85" numOctaves="2" seed="3" result="noise">
        <animate attributeName="seed" values="1;2;3;4;5;6" dur="0.6s" calcMode="discrete" repeatCount="indefinite"/>
      </feTurbulence>
      <feColorMatrix type="matrix" values="0 0 0 0 1  0 0 0 0 1  0 0 0 0 1  0 0 0 0.9 0"/>
    </filter>

    <!-- soft glow for the title -->
    <filter id="soft" x="-20%" y="-40%" width="140%" height="180%">
      <feGaussianBlur stdDeviation="14"/>
    </filter>
  </defs>

  <style>
    .mono { font-family: 'JetBrains Mono', 'SFMono-Regular', Consolas, 'Courier New', monospace; }
    .sans { font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif; }
    .code { font-size: 14px; fill: #8A8A8A; }
    .kw   { fill: #D0D0D0; }
    .dim  { fill: #555; }
    .blink { animation: blink 1s steps(1) infinite; }
    @keyframes blink { 50% { opacity: 0; } }
    .rec { animation: blink 1.6s steps(1) infinite; }
    .flicker { animation: flicker 5s linear infinite; }
    @keyframes flicker {
      0%, 92%, 100% { opacity: 1; }
      93% { opacity: 0.82; }
      95% { opacity: 1; }
      97% { opacity: 0.88; }
    }
    .scan { animation: scan 7s linear infinite; }
    @keyframes scan { from { transform: translateY(-20px); } to { transform: translateY(420px); } }
  </style>

  <!-- base -->
  <rect width="1200" height="400" fill="url(#glow)"/>

  <!-- code, left and right, faded toward center -->
  <g mask="url(#codeMask)" class="mono code">
    <text x="48" y="104"><tspan class="kw">const</tspan> reyn = {</text>
    <text x="48" y="126">  role: <tspan class="kw">"fullstack"</tspan>,</text>
    <text x="48" y="148">  stack: [<tspan class="kw">"React"</tspan>, <tspan class="kw">"TS"</tspan>],</text>
    <text x="48" y="170">  status: <tspan class="kw">"learning"</tspan>,</text>
    <text x="48" y="192">};</text>
    <text x="48" y="236" class="dim">// always exploring</text>
    <text x="48" y="258" class="dim">// new technologies</text>

    <text x="868" y="104"><tspan class="kw">export default function</tspan> App() {</text>
    <text x="868" y="126">  <tspan class="kw">return</tspan> (</text>
    <text x="868" y="148">    &lt;<tspan class="kw">Future</tspan> /&gt;</text>
    <text x="868" y="170">  );</text>
    <text x="868" y="192">}</text>
    <text x="868" y="236" class="dim">// build. ship. repeat.</text>
  </g>

  <!-- title glow -->
  <text x="600" y="214" text-anchor="middle" class="sans" font-size="124" font-weight="800" letter-spacing="14" fill="#FFFFFF" opacity="0.35" filter="url(#soft)">REYN.</text>

  <!-- title, chrome -->
  <g class="flicker">
    <text x="600" y="214" text-anchor="middle" class="sans" font-size="124" font-weight="800" letter-spacing="14" fill="url(#chrome)">REYN.</text>
    <text x="600" y="214" text-anchor="middle" class="sans" font-size="124" font-weight="800" letter-spacing="14" fill="url(#sweep)">REYN.</text>
  </g>

  <!-- divider -->
  <rect x="380" y="238" width="440" height="1.5" fill="url(#chromeLine)"/>

  <!-- subtitle -->
  <text x="600" y="272" text-anchor="middle" class="sans" font-size="16" font-weight="600" letter-spacing="8" fill="#C8C8C8">FULL STACK DEVELOPER  ·  IT STUDENT</text>

  <!-- tagline with blinking cursor -->
  <text x="600" y="304" text-anchor="middle" class="mono" font-size="13" fill="#777">&gt; building digital experiences<tspan class="blink" fill="#E0E0E0">_</tspan></text>

  <!-- scanline -->
  <rect class="scan" x="0" y="0" width="1200" height="2" fill="#FFFFFF" opacity="0.05"/>

  <!-- film grain -->
  <rect width="1200" height="400" filter="url(#grain)" opacity="0.09"/>

  <!-- vignette -->
  <rect width="1200" height="400" fill="url(#vignette)"/>

  <!-- letterbox bars -->
  <rect x="0" y="0" width="1200" height="34" fill="#000"/>
  <rect x="0" y="366" width="1200" height="34" fill="#000"/>
  <rect x="0" y="34" width="1200" height="1" fill="url(#chromeLine)" opacity="0.7"/>
  <rect x="0" y="365" width="1200" height="1" fill="url(#chromeLine)" opacity="0.7"/>

  <!-- camera HUD -->
  <g class="mono" font-size="11" fill="#9A9A9A" letter-spacing="2">
    <circle class="rec" cx="52" cy="17.5" r="4" fill="#E8E8E8"/>
    <text x="64" y="21.5">REC</text>
    <text x="1148" y="21.5" text-anchor="end">DEV CAM 01</text>
    <text x="52" y="388">CODE. CREATE. LEARN. REPEAT.</text>
    <text x="1148" y="388" text-anchor="end">2026</text>
  </g>

  <!-- viewfinder corners -->
  <g stroke="#BDBDBD" stroke-width="1.5" fill="none" opacity="0.6">
    <path d="M40 58 V48 H50"/>
    <path d="M1160 58 V48 H1150"/>
    <path d="M40 342 V352 H50"/>
    <path d="M1160 342 V352 H1150"/>
  </g>
<metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTpmZmQzMTI4NS0yYzQzLTRiNWQtYjUxYy0yMDQ0NjQ1ZjFiM2MAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaDtTM0DH1U+YFesrH9T//RAAAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDo0YzcyNzU3OC03MzE0LTQ0MDgtODk1ZC03YWU4NTk2MGNlYmJscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNoJPnKor6pcR5eCu5H+3CTjAAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFggoaPeZ+DA8yrMraIVKwJm8UnB5OtOG0EdqMXu+hvFnU+kZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaGCO2f7pUoKVT76rqLvUfk8AAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYIHCAAGl7p5WAfYIQrY9X2oJuqai1tZ+O/cOsEaw243bPZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GRvsZmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOmZmZDMxMjg1LTJjNDMtNGI1ZC1iNTFjLTIwNDQ2NDVmMWIzYy9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOjMzY2IzMmZjLTM0ZmItNGM3MC04MjA3LThkMjczNjE5NjdhOHJjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCCho95n4MDzKsytohUrAmbxScHk604bQR2oxe76G8WdT6JjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFgg+8aJ9ORup21EZWAz3Up5Y+fP/lYcMIrzRJV2AhpjJUiiY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFggsUDsQ5GDW70GDWahz51GpKZSBxtSdFBEGO9FcbV6exd0Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQCxvCkfIgYJ5ZZbBBLA8kOyWtXiiYCQJoBaSh6l0WDFuXrfbzo0yBb9rja5R1vKn/Ab0mjwLqEvoeIXknP76vT0=</c2pa:manifest></metadata></svg>
"./banner.svg" alt="REYN. Full Stack Developer and IT Student" width="100%" />
</p>

<h3 align="center">
  <samp>HELLO, WORLD. WELCOME TO MY GITHUB.</samp>
</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=3000&pause=1000&color=C0C0C0&center=true&vCenter=true&width=500&lines=Building+digital+experiences.;Learning+and+creating+every+day.;Turning+ideas+into+reality." />
</p>

<p align="center">
  <a href="https://github.com/Reynflrs5">
    <img src="https://img.shields.io/badge/GITHUB-0D0D0D?style=for-the-badge&logo=github&logoColor=E8E8E8&labelColor=0D0D0D&color=2A2A2A" />
  </a>
  <img src="https://img.shields.io/badge/STATUS-LEARNING-0D0D0D?style=for-the-badge&logo=codeigniter&logoColor=C0C0C0&labelColor=1A1A1A&color=C0C0C0" />
  <img src="https://img.shields.io/badge/FOCUS-FULL_STACK-0D0D0D?style=for-the-badge&logo=react&logoColor=C0C0C0&labelColor=1A1A1A&color=8A8A8A" />
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D0D0D,50:C0C0C0,100:0D0D0D&height=2&section=header" width="100%" />

<!-- ================= ABOUT ME ================= -->

<h3>01 &nbsp;/&nbsp; ABOUT ME</h3>

<p>
  I'm <b>Reyn</b>, an aspiring developer passionate about building modern web applications, exploring technology, and creating digital experiences.
</p>

<table>
  <tr>
    <td>▪️ &nbsp;Currently learning and sharpening my development skills</td>
  </tr>
  <tr>
    <td>▪️ &nbsp;Interested in full stack development and networking</td>
  </tr>
  <tr>
    <td>▪️ &nbsp;Experienced with React.js projects</td>
  </tr>
  <tr>
    <td>▪️ &nbsp;Enjoy creating functional and creative applications</td>
  </tr>
  <tr>
    <td>▪️ &nbsp;Always exploring new technologies</td>
  </tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D0D0D,50:C0C0C0,100:0D0D0D&height=2&section=header" width="100%" />

<!-- ================= TECH STACK ================= -->

<h3>02 &nbsp;/&nbsp; TECH STACK</h3>

<p><samp>LANGUAGES &amp; FRAMEWORKS</samp></p>

<p align="left">
  <img src="https://skillicons.dev/icons?i=html,css,js,react,ts&theme=dark" />
</p>

<p><samp>TOOLS &amp; ENVIRONMENT</samp></p>

<p align="left">
  <img src="https://skillicons.dev/icons?i=git,github,vscode,figma&theme=dark" />
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D0D0D,50:C0C0C0,100:0D0D0D&height=2&section=header" width="100%" />

<!-- ================= PROJECTS ================= -->

<h3>03 &nbsp;/&nbsp; SELECTED PROJECTS</h3>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⬛ LearnNetServ</h3>
      <p>A learning platform focused on networking and technology.</p>
      <img src="https://img.shields.io/badge/REACT.JS-0D0D0D?style=flat-square&logo=react&logoColor=C0C0C0&labelColor=1A1A1A&color=C0C0C0" />
    </td>
    <td width="50%" valign="top">
      <h3>⬛ Car Rental System</h3>
      <p>A project focused on car rental management.</p>
      <img src="https://img.shields.io/badge/TYPESCRIPT-0D0D0D?style=flat-square&logo=typescript&logoColor=C0C0C0&labelColor=1A1A1A&color=C0C0C0" />
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/Reynflrs5?tab=repositories">
    <img src="https://img.shields.io/badge/VIEW_ALL_PROJECTS-E8E8E8?style=for-the-badge&logo=github&logoColor=0D0D0D" />
  </a>
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D0D0D,50:C0C0C0,100:0D0D0D&height=2&section=header" width="100%" />

<!-- ================= GITHUB STATS ================= -->

<h3>04 &nbsp;/&nbsp; GITHUB STATISTICS</h3>

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Reynflrs5&show_icons=true&bg_color=0D0D0D&border_color=3A3A3A&title_color=E8E8E8&text_color=9A9A9A&icon_color=C0C0C0&rank_icon=github" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Reynflrs5&layout=compact&bg_color=0D0D0D&border_color=3A3A3A&title_color=E8E8E8&text_color=9A9A9A" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Reynflrs5&background=0D0D0D&stroke=3A3A3A&ring=C0C0C0&fire=E8E8E8&currStreakLabel=E8E8E8&sideLabels=9A9A9A&currStreakNum=FFFFFF&sideNums=E8E8E8&dates=777777&border=3A3A3A" width="80%" />
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D0D0D,50:C0C0C0,100:0D0D0D&height=2&section=header" width="100%" />

<!-- ================= CONTRIBUTIONS ================= -->

<h3>05 &nbsp;/&nbsp; CONTRIBUTION ACTIVITY</h3>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Reynflrs5&bg_color=0D0D0D&color=E8E8E8&line=C0C0C0&point=FFFFFF&area=true&area_color=8A8A8A&hide_border=true" width="100%" />
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D0D0D,50:C0C0C0,100:0D0D0D&height=2&section=header" width="100%" />

<!-- ================= CONNECT ================= -->

<h3>06 &nbsp;/&nbsp; CONNECT WITH ME</h3>

<p align="left">
  <a href="https://github.com/Reynflrs5">
    <img src="https://img.shields.io/badge/GITHUB-E8E8E8?style=for-the-badge&logo=github&logoColor=0D0D0D" />
  </a>
</p>

<!-- ================= FOOTER ================= -->

<p align="center">
  <samp>CODE. CREATE. LEARN. REPEAT.</samp>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D0D0D,50:5A5A5A,100:0D0D0D&height=90&section=footer" width="100%" />
</p>

<p align="center">
  <sub>© 2026 REYN. ALL RIGHTS RESERVED.</sub>
</p>
