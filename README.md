<div class="ht-banner-wrap">
  <a href="https://himanshutanwar.vercel.app" class="ht-banner" target="_blank" rel="noopener">
    <div class="ht-grid"></div>
    <div class="ht-orb ht-orb-1"></div>
    <div class="ht-orb ht-orb-2"></div>
    <div class="ht-content">
      <span class="ht-badge">● AVAILABLE FOR AI PROJECTS</span>
      <h1 class="ht-title">HIMANSHU TANWAR</h1>
      <p class="ht-subtitle">AI Engineer <span class="ht-cursor">_</span></p>
    </div>
  </a>
</div>

<style>
  .ht-banner-wrap {
    width: 100%;
    font-family: 'JetBrains Mono', 'Fira Code', monospace;
  }

  .ht-banner {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 100%;
    min-height: 220px;
    border-radius: 16px;
    overflow: hidden;
    text-decoration: none;
    background: #07090f;
    border: 1px solid rgba(255, 255, 255, 0.08);
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
  }

  /* Moving perspective grid */
  .ht-grid {
    position: absolute;
    inset: -50%;
    background-image:
      linear-gradient(rgba(255, 115, 0, 0.12) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255, 115, 0, 0.12) 1px, transparent 1px);
    background-size: 36px 36px;
    transform: perspective(400px) rotateX(45deg);
    animation: gridMove 8s linear infinite;
  }

  /* Floating ambient glow orbs */
  .ht-orb {
    position: absolute;
    border-radius: 50%;
    filter: blur(70px);
    opacity: 0.55;
    animation: floatOrb 7s ease-in-out infinite alternate;
  }

  .ht-orb-1 {
    width: 260px;
    height: 260px;
    background: #ff5e00;
    top: -80px;
    left: 10%;
  }

  .ht-orb-2 {
    width: 240px;
    height: 240px;
    background: #d946ef;
    bottom: -90px;
    right: 12%;
    animation-delay: -3.5s;
  }

  .ht-content {
    position: relative;
    z-index: 2;
    text-align: center;
    padding: 24px;
  }

  .ht-badge {
    display: inline-block;
    font-size: 0.72rem;
    letter-spacing: 2px;
    color: #fdba74;
    background: rgba(255, 94, 0, 0.14);
    border: 1px solid rgba(253, 186, 116, 0.35);
    padding: 5px 12px;
    border-radius: 999px;
    margin-bottom: 14px;
  }

  .ht-title {
    margin: 0;
    font-size: clamp(1.8rem, 4vw, 3rem);
    font-weight: 800;
    letter-spacing: 4px;
    background: linear-gradient(90deg, #ffffff, #fdba74, #f472b6, #ffffff);
    background-size: 250% auto;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    animation: shimmer 5s linear infinite;
  }

  .ht-subtitle {
    margin: 10px 0 0;
    font-size: 1.05rem;
    color: #cbd5e1;
    letter-spacing: 2px;
  }

  .ht-cursor {
    color: #ff5e00;
    font-weight: bold;
    animation: blink 1s step-end infinite;
  }

  @keyframes gridMove {
    0% { transform: perspective(400px) rotateX(45deg) translateY(0); }
    100% { transform: perspective(400px) rotateX(45deg) translateY(36px); }
  }

  @keyframes floatOrb {
    0% { transform: translate(0, 0) scale(1); }
    100% { transform: translate(35px, -25px) scale(1.15); }
  }

  @keyframes shimmer {
    0% { background-position: 0% center; }
    100% { background-position: 250% center; }
  }

  @keyframes blink {
    50% { opacity: 0; }
  }
</style>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/himanshu-tanwar-ai)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tanwar21-code)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/hi_tanwar)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hitanwar@hotmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-6D28D9?style=for-the-badge&logo=vercel&logoColor=white)](https://himanshutanwar.vercel.app)

</div>

### Tech Stack

#### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)

#### AI & Machine Learning
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![Anaconda](https://img.shields.io/badge/Anaconda-44A833?style=for-the-badge&logo=anaconda&logoColor=white)

#### Frontend
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

#### Backend & Database
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express&logoColor=61DAFB)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-039BE5?style=for-the-badge&logo=firebase&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

#### Deployment & Collaboration
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Confluence](https://img.shields.io/badge/Confluence-172B4D?style=for-the-badge&logo=confluence&logoColor=white)

#### Design & Tools
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Framer](https://img.shields.io/badge/Framer-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![Adobe](https://img.shields.io/badge/Adobe-FF0000?style=for-the-badge&logo=adobe&logoColor=white)
![Canva](https://img.shields.io/badge/Canva-00C4CC?style=for-the-badge&logo=canva&logoColor=white)
# 📊 GitHub Stats:
![](https://github-readme-stats.shion.dev/api?username=tanwar21-code&theme=dark&hide_border=false&include_all_commits=true&count_private=true)<br/>
![](https://streak-stats.demolab.com/?user=tanwar21-code&theme=dark&hide_border=false)<br/>
![](https://github-readme-stats.shion.dev/api/top-langs/?username=tanwar21-code&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

### 🔝 Top Contributed Repo
![](https://github-contributor-stats.vercel.app/api?username=tanwar21-code&limit=5&theme=dark&combine_all_yearly_contributions=true)


![Profile view counter on GitHub](https://komarev.com/ghpvc/?username=tanwar21-code)

