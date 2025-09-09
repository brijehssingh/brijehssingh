// index.tsx – Brijesh profile with responsive side‑by‑side stat cards
// React-safe URLs, minimal inline styles, and simple runtime URL tests to avoid React error #130.

import React, { useEffect } from "react";

const USERNAME = "brijehssingh"; // https://github.com/brijehssingh

const LINKS = {
  linkedin: "https://www.linkedin.com/in/bsingh0785/",
  gfg: "https://www.geeksforgeeks.org/user/brijesh90ts/",
  leetcode: "https://leetcode.com/u/brijesh_07070/",
  email: "mailto:brijeshkumar4705r@gmail.com",
  github: `https://github.com/${USERNAME}`,
};

const ICONS = {
  linkedin:
    "https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg",
  gfg:
    "https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/geeks-for-geeks.svg",
  leetcode:
    "https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/leetcode.svg",
  github: "https://raw.githubusercontent.com/devicons/devicon/master/icons/github/github-original.svg",
  codingGif:
    "https://user-images.githubusercontent.com/55389276/140866485-8fb1c876-9a8f-4d6a-98dc-08c4981eaf70.gif",
};

const STATS = {
  topLangs: `https://github-readme-stats.vercel.app/api/top-langs?username=${USERNAME}&show_icons=true&theme=tokyonight&locale=en&layout=compact`,
  profile: `https://github-readme-stats.vercel.app/api?username=${USERNAME}&theme=tokyonight&show_icons=true&locale=en`,
  streak: `https://github-readme-streak-stats.herokuapp.com/?user=${USERNAME}&theme=tokyonight`,
};

function isLikelyUrl(url: string): boolean {
  if (typeof url !== "string" || url.length < 8) return false;
  if (/^https?:\/\//i.test(url)) return true;
  try {
    new URL(url);
    return true;
  } catch {
    return false;
  }
}

export default function BrijeshProfile(): JSX.Element {
  useEffect(() => {
    const urls = Object.values({ ...LINKS, ...ICONS, ...STATS });
    urls.forEach((value) => {
      console.assert(
        typeof value === "string" && isLikelyUrl(value),
        `${value} is not a valid URL string`,
      );
    });
  }, []);

  return (
    <main style={{ fontFamily: "system-ui, Segoe UI, Roboto, sans-serif" }}>
      {/* minimal CSS for responsive stats grid */}
      <style>{`
        .statsGrid { display: grid; gap: 16px; }
        @media (min-width: 900px) {
          .statsGrid { grid-template-columns: repeat(3, 1fr); align-items: start; }
        }
      `}</style>

      <section style={{ textAlign: "center", marginTop: 16 }}>
        <h1>Hi 👋, I'm Brijesh Singh</h1>
        <h3>A Software Developer from India</h3>
      </section>

      <section style={{ display: "flex", gap: 24, alignItems: "flex-start", marginTop: 16, flexWrap: "wrap" }}>
        <img
          src={ICONS.codingGif}
          alt="Animated coding illustration"
          width={400}
          height={300}
          loading="lazy"
          style={{ borderRadius: 12, boxShadow: "0 4px 18px rgba(0,0,0,0.15)" }}
        />

        <ul style={{ margin: 0, paddingLeft: 18, lineHeight: 1.8 }}>
          <li>
            🌱 I’m currently learning <strong>Next.js</strong>
          </li>
          <li>
            💬 Ask me about <strong>MERN Stack, C++, Embedded Software, Data Structures</strong>
          </li>
          <li>
            📫 How to reach me: <a href={LINKS.email}>brijeshkumar4705r@gmail.com</a>
          </li>
          <li>
            ⚡ Fun fact: <em>Yeah, There's Nothing Fun &gt;_&lt; :(</em>
          </li>
        </ul>
      </section>

      <section style={{ marginTop: 28 }}>
        <h3>Connect with me</h3>
        <nav style={{ display: "flex", gap: 16, alignItems: "center", flexWrap: "wrap" }}>
          <a href={LINKS.github} target="_blank" rel="noopener noreferrer" aria-label="GitHub">
            <img src={ICONS.github} alt="GitHub" width={40} height={40} loading="lazy" />
          </a>
          <a href={LINKS.linkedin} target="_blank" rel="noopener noreferrer" aria-label="LinkedIn">
            <img src={ICONS.linkedin} alt="LinkedIn" width={40} height={30} loading="lazy" />
          </a>
          <a href={LINKS.gfg} target="_blank" rel="noopener noreferrer" aria-label="GeeksForGeeks">
            <img src={ICONS.gfg} alt="GeeksForGeeks" width={40} height={30} loading="lazy" />
          </a>
          <a href={LINKS.leetcode} target="_blank" rel="noopener noreferrer" aria-label="LeetCode">
            <img src={ICONS.leetcode} alt="LeetCode" width={40} height={30} loading="lazy" />
          </a>
        </nav>
      </section>

      <section style={{ marginTop: 28 }}>
        <h3>Languages &amp; Tools</h3>
        <div style={{ display: "flex", gap: 16, flexWrap: "wrap", alignItems: "center" }}>
          <a href="https://www.cprogramming.com/" target="_blank" rel="noreferrer">
            <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/c/c-original.svg" alt="C" width={40} height={40} loading="lazy" />
          </a>
          <a href="https://www.w3schools.com/cpp/" target="_blank" rel="noreferrer">
            <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/cplusplus/cplusplus-original.svg" alt="C++" width={40} height={40} loading="lazy" />
          </a>
          <a href="https://expressjs.com" target="_blank" rel="noreferrer">
            <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/express/express-original-wordmark.svg" alt="Express" width={40} height={40} loading="lazy" />
          </a>
          <a href="https://www.w3.org/html/" target="_blank" rel="noreferrer">
            <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original-wordmark.svg" alt="HTML5" width={40} height={40} loading="lazy" />
          </a>
          <a href="https://www.java.com" target="_blank" rel="noreferrer">
            <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" alt="Java" width={40} height={40} loading="lazy" />
          </a>
          <a href="https://www.mongodb.com/" target="_blank" rel="noreferrer">
            <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original-wordmark.svg" alt="MongoDB" width={40} height={40} loading="lazy" />
          </a>
          <a href="https://nodejs.org" target="_blank" rel="noreferrer">
            <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original-wordmark.svg" alt="Node.js" width={40} height={40} loading="lazy" />
          </a>
          <a href="https://reactjs.org/" target="_blank" rel="noreferrer">
            <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="React" width={40} height={40} loading="lazy" />
          </a>
        </div>
      </section>

      <section style={{ marginTop: 28 }}>
        <h3>GitHub Stats</h3>
        <div className="statsGrid">
          <img src={STATS.topLangs} alt="Top languages card" loading="lazy" />
          <img src={STATS.profile} alt="GitHub profile stats" loading="lazy" />
          <img src={STATS.streak} alt="GitHub contribution streak" loading="lazy" />
        </div>
      </section>
    </main>
  );
}
