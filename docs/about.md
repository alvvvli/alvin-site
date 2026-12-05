<style>

.hero {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  gap: 15px;
  margin-bottom: 20px;
}

.hero-images {
  display: flex;
  flex-direction: column;
  gap: 15px;
  width: 270px;
  flex-shrink: 0;
}

.hero-images img {
  width: 100%;
  border-radius: 12px;
  box-shadow: 0 0 12px rgba(0,0,0,0.4);
}

.hero-text {
  flex: 1;
  min-width: 240px;
}

/* Custom tag pills */
.badge-cluster {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 15px;
  margin-bottom: 15px;
}

.badge-cluster span {
  background-color: rgba(63, 81, 181, 0.16);
  color: #9fa8da;
  border: 1px solid rgba(92, 107, 192, 0.45);
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 0.85em;
  font-family: monospace;
  white-space: nowrap;
  transition:
    border-color 0.15s ease,
    background-color 0.15s ease,
    color 0.15s ease,
    transform 0.15s ease;
}

.badge-cluster span:hover {
  background-color: rgba(63, 81, 181, 0.28);
  border-color: #7986cb;
  color: #c5cae9;
  transform: translateY(-1px);
}

/* Mobile */
@media (max-width: 768px) {
  .hero {
    flex-direction: column;
    align-items: center;
    text-align: center;
  }

  .hero-images {
    width: 60%;
    max-width: 320px;
  }

  .hero-images img {
    width: 100%;
  }

  .hero-text {
    text-align: center;
    width: 100%;
  }

  .badge-cluster {
    justify-content: center;
  }
}

</style>

<div class="hero">

<div class="hero-images">
<img src="/alvin-site/JPG_VID/ila2026.jpeg" alt="ILA Berlin">
<img src="/alvin-site/JPG_VID/itn26.jpg" alt="ITN26">
</div>

<div class="hero-text">

<p><strong>I'm Alvin.</strong></p>

<p>My work focuses on the intersection of systems engineering, industrial automation, and transport infrastructure.</p>

<p>My approach connects system-level architecture with operational reality—from aerospace and rail networks to robotic manufacturing systems. I use simulation, data analytics, and model-based engineering methods to understand system behaviour, identify constraints, and improve reliability.</p>

<p>Engineering systems that are not only technically sound, but operationally dependable.</p>


<div class="badge-cluster">
  <span>UC Berkeley</span>
  <span>National University of Singapore</span>
  <span>GE Vernova</span>
  <span>CEVA Logistics</span>
  <span>Systems Engineering</span>
  <span>Digital Twins</span>
  <span>Siemens Tecnomatix</span>
  <span>Python &amp; SQL</span>
</div>

</div>
</div>
