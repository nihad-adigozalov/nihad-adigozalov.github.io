---
# the default layout is 'page'
icon: fas fa-award
order: 4
---

<style>
  .cert-wrap {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1.5rem;
    margin: 2rem 0 3rem;
  }
  .cert-card {
    display: block;
    width: 100%;
    border-radius: 14px;
    overflow: hidden;
    border: 1px solid rgba(255, 255, 255, 0.08);
    box-shadow: 0 10px 35px rgba(0, 0, 0, 0.45);
    transition: transform 0.25s ease, box-shadow 0.25s ease;
  }
  .cert-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 16px 45px rgba(0, 0, 0, 0.6);
  }
  .cert-card img {
    display: block;
    width: 100%;
    height: auto;
    margin: 0;
    border-radius: 0;
  }
  .cert-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.6rem;
    padding: 0.7rem 1.4rem;
    border-radius: 999px;
    border: 1px solid rgba(255, 255, 255, 0.15);
    text-align: center;
    font-weight: 500;
    text-decoration: none !important;
    border-bottom: 1px solid rgba(255, 255, 255, 0.15) !important;
    transition: background 0.2s ease, border-color 0.2s ease;
  }
  .cert-btn:hover {
    background: rgba(255, 255, 255, 0.07);
    border-color: rgba(255, 255, 255, 0.35) !important;
  }
</style>

<div class="cert-wrap">
  <a class="cert-card" href="https://www.credly.com/badges/e425d937-ed4e-403c-a1cb-7f74a55ac734/public_url" target="_blank" rel="noopener">
    <img src="/assets/img/certificates/CWES.jpg" alt="HTB CWES">
  </a>
  <a class="cert-btn" href="https://www.credly.com/badges/e425d937-ed4e-403c-a1cb-7f74a55ac734/public_url" target="_blank" rel="noopener">
    <i class="fas fa-circle-check"></i>
    Hack The Box Certified Web Exploitation Specialist (HTB CWES)
  </a>
</div>