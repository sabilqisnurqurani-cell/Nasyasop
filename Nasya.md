<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Portofolio Pribadi - Sistem Informasi Profil</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: "Poppins", sans-serif;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background: #f7f8fc;
      color: #333;
      overflow-x: hidden;
    }

    header {
      background: #0a74da;
      color: white;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 20px 50px;
      position: sticky;
      top: 0;
      z-index: 1000;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
    }

    header h1 {
      font-size: 24px;
      font-weight: bold;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin: 0 15px;
      font-weight: 500;
      transition: color 0.3s;
    }

    nav a:hover {
      color: #ffeb3b;
    }

    .hero {
      background: linear-gradient(rgba(10, 116, 218, 0.7), rgba(10, 116, 218, 0.7)),
                  url('https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&fit=crop&w=1400&q=80')
                  no-repeat center/cover;
      color: white;
      height: 85vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 20px;
      animation: fadeIn 1.5s ease;
    }

    .hero h2 {
      font-size: 40px;
      margin-bottom: 15px;
    }

    .hero p {
      max-width: 600px;
      font-size: 18px;
    }

    section {
      padding: 60px 50px;
      text-align: center;
    }

    section h2 {
      font-size: 28px;
      margin-bottom: 20px;
      color: #0a74da;
    }

    .about p {
      max-width: 700px;
      margin: auto;
      font-size: 16px;
      line-height: 1.6;
    }

    .skills {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 15px;
      margin-top: 30px;
    }

    .skill {
      background: white;
      border-radius: 10px;
      padding: 15px 25px;
      box-shadow: 0 3px 8px rgba(0, 0, 0, 0.1);
      transition: transform 0.3s;
      opacity: 0;
      transform: translateY(30px);
    }

    .skill.show {
      opacity: 1;
      transform: translateY(0);
      transition: all 0.8s ease;
    }

    .projects {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin-top: 30px;
    }

    .project {
      background: white;
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
      transition: 0.3s;
      opacity: 0;
      transform: translateY(30px);
    }

    .project.show {
      opacity: 1;
      transform: translateY(0);
      transition: all 0.8s ease;
    }

    .project:hover {
      transform: translateY(-5px);
    }

    .project img {
      width: 100%;
      height: 160px;
      object-fit: cover;
    }

    .project h3 {
      margin: 15px;
      color: #0a74da;
    }

    .project p {
      margin: 0 15px 15px;
      font-size: 14px;
      color: #555;
    }

    form {
      max-width: 500px;
      margin: 0 auto;
      text-align: left;
    }

    input, textarea {
      width: 100%;
      padding: 10px;
      margin-bottom: 15px;
      border: 1px solid #ccc;
      border-radius: 6px;
    }

    button {
      background: #0a74da;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 6px;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background: #084e9b;
    }

    footer {
      background: #222;
      color: white;
      text-align: center;
      padding: 20px;
      margin-top: 50px;
    }

    /* Efek fadeIn umum */
    .fade-in {
      opacity: 0;
      transform: translateY(40px);
      transition: opacity 1s ease, transform 1s ease;
    }

    .fade-in.show {
      opacity: 1;
      transform: translateY(0);
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @media (max-width: 600px) {
      header {
        flex-direction: column;
        text-align: center;
      }

      nav a {
        display: block;
        margin: 10px 0;
      }

      .hero h2 {
        font-size: 28px;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>Portofolio Saya</h1>
    <nav>
      <a href="#home">Beranda</a>
      <a href="#about">Tentang</a>
      <a href="#skills">Keahlian</a>
      <a href="#projects">Proyek</a>
      <a href="#contact">Kontak</a>
    </nav>
  </header>

  <section id="home" class="hero">
    <h2>Halo, Saya <span id="nama">nasya luthfiana</span></h2>
    <p>Web Developer & Desainer Digital. Saya membantu membuat website modern, cepat, dan menarik.</p>
  </section>

  <section id="about" class="about fade-in">
    <h2>Tentang Saya</h2>
    <p>
      Saya adalah seorang pengembang web dan desainer yang berfokus pada pembuatan sistem informasi, landing page, dan aplikasi web yang responsif.
      Saya memiliki pengalaman dalam HTML, CSS, JavaScript, dan PHP. Tujuan saya adalah menghadirkan solusi digital yang mudah digunakan dan efisien.
    </p>
  </section>

  <section id="skills">
    <h2>Keahlian</h2>
    <div class="skills">
      <div class="skill fade-in">HTML5</div>
      <div class="skill fade-in">CSS3</div>
      <div class="skill fade-in">JavaScript</div>
      <div class="skill fade-in">PHP</div>
      <div class="skill fade-in">MySQL</div>
      <div class="skill fade-in">UI/UX Design</div>
    </div>
  </section>

  <section id="projects">
    <h2>Proyek Saya</h2>
    <div class="projects">
      <div class="project fade-in">
        <img src="https://images.unsplash.com/photo-1581276879432-15a19d654956?auto=format&fit=crop&w=500&q=80" alt="Project 1" />
        <h3>Sistem Informasi Sekolah</h3>
        <p>Website manajemen data sekolah dengan fitur pendaftaran online dan dashboard admin.</p>
      </div>
      <div class="project fade-in">
        <img src="https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=500&q=80" alt="Project 2" />
        <h3>Landing Page Produk</h3>
        <p>Landing page interaktif untuk promosi produk digital dengan desain modern dan responsif.</p>
      </div>
      <div class="project fade-in">
        <img src="https://images.unsplash.com/photo-1504691342899-6ce80357279f?auto=format&fit=crop&w=500&q=80" alt="Project 3" />
        <h3>Website Portofolio</h3>
        <p>Profil profesional untuk menampilkan pengalaman dan karya dengan animasi ringan.</p>
      </div>
    </div>
  </section>

  <section id="contact" class="fade-in">
    <h2>Hubungi Saya</h2>
    <form id="contactForm">
      <input type="text" id="name" placeholder="Nama Anda" required>
      <input type="email" id="email" placeholder="Email Anda" required>
      <textarea id="message" rows="5" placeholder="Pesan Anda..." required></textarea>
      <button type="submit">Kirim Pesan</button>
    </form>
  </section>

  <footer>
    <p>&copy; 2025 nasya luthfiana | Dibuat dengan ❤️ menggunakan HTML, CSS, dan JavaScript</p>
  </footer>

  <script>
    // Efek pengetikan nama
    const nama = document.getElementById('nama');
    let text = nama.textContent;
    nama.textContent = '';
    let i = 0;
    function ketik() {
      if (i < text.length) {
        nama.textContent += text.charAt(i);
        i++;
        setTimeout(ketik, 100);
      }
    }
    ketik();

    // Efek muncul saat scroll (fade-in)
    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('show');
        }
      });
    }, { threshold: 0.2 });

    document.querySelectorAll('.fade-in, .skill, .project').forEach(el => {
      observer.observe(el);
    });

    // Pesan kontak
    document.getElementById('contactForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const name = document.getElementById('name').value;
      alert("Terima kasih, " + name + "! Pesan Anda telah dikirim.");
      this.reset();
    });
  </script>
</body>
</html># Nasyasop
