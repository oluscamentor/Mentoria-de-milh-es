<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Como Viralizar na Internet 🚀 | Curso Exclusivo</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Poppins", sans-serif;
        }

        body {
            background: linear-gradient(135deg, #833ab4, #fd1d1d, #fcb045);
            color: #fff;
            overflow-x: hidden;
        }

        header {
            text-align: center;
            padding: 80px 20px;
        }

        header h1 {
            font-size: 3rem;
            font-weight: 700;
            text-transform: uppercase;
            line-height: 1.2;
        }

        header p {
            font-size: 1.2rem;
            margin-top: 15px;
            color: #ffe;
        }

        .cta-button {
            background: #fff;
            color: #fd1d1d;
            padding: 15px 35px;
            border: none;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: bold;
            margin-top: 30px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .cta-button:hover {
            background: #fcb045;
            color: #fff;
            transform: scale(1.05);
        }

        section {
            padding: 60px 20px;
            text-align: center;
        }

        .benefits {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
            margin-top: 40px;
        }

        .benefit-card {
            background: rgba(255, 255, 255, 0.15);
            padding: 25px;
            border-radius: 15px;
            backdrop-filter: blur(10px);
            transition: transform 0.3s ease;
        }

        .benefit-card:hover {
            transform: translateY(-10px);
        }

        .benefit-card h3 {
            margin-bottom: 10px;
            font-size: 1.3rem;
            color: #fff;
        }

        .benefit-card p {
            font-size: 0.95rem;
            color: #fdfdfd;
        }

        .form-section {
            background: #fff;
            color: #333;
            padding: 70px 20px;
            text-align: center;
        }

        .form-section h2 {
            font-size: 2rem;
            margin-bottom: 20px;
        }

        form {
            max-width: 500px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        input, textarea {
            padding: 12px 15px;
            border-radius: 10px;
            border: 1px solid #ccc;
            font-size: 1rem;
        }

        input:focus, textarea:focus {
            outline: none;
            border-color: #fd1d1d;
        }

        button[type="submit"] {
            background: linear-gradient(135deg, #833ab4, #fd1d1d, #fcb045);
            color: #fff;
            border: none;
            padding: 15px;
            font-size: 1.1rem;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        button[type="submit"]:hover {
            transform: scale(1.05);
        }

        .success-message {
            display: none;
            background: linear-gradient(135deg, #00b09b, #96c93d);
            color: #fff;
            padding: 20px;
            border-radius: 10px;
            margin-top: 20px;
            font-weight: 500;
            animation: fadeIn 0.6s ease;
        }

        .error-message {
            display: none;
            background: linear-gradient(135deg, #ff416c, #ff4b2b);
            color: #fff;
            padding: 20px;
            border-radius: 10px;
            margin-top: 20px;
            font-weight: 500;
            animation: fadeIn 0.6s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        footer {
            background: rgba(0, 0, 0, 0.2);
            padding: 25px;
            text-align: center;
            font-size: 0.9rem;
            color: #fff;
        }

        @media (max-width: 768px) {
            header h1 {
                font-size: 2rem;
            }
            header p {
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>Descubra o Segredo para Viralizar na Internet 🚀</h1>
        <p>Aprenda as estratégias que os maiores influenciadores usam para alcançar milhões de pessoas todos os dias.</p>
        <button class="cta-button" onclick="document.getElementById('formulario').scrollIntoView({behavior: 'smooth'})">
            Quero Viralizar Agora
        </button>
    </header>

    <section>
        <h2>O que você vai aprender</h2>
        <div class="benefits">
            <div class="benefit-card">
                <h3>🔥 Domine os Algoritmos</h3>
                <p>Entenda como as plataformas pensam e use isso a seu favor para aparecer mais.</p>
            </div>
            <div class="benefit-card">
                <h3>🎬 Conteúdo Irresistível</h3>
                <p>Aprenda a criar vídeos e posts que prendem atenção e geram compartilhamentos.</p>
            </div>
            <div class="benefit-card">
                <h3>📈 Crescimento Real</h3>
                <p>Transforme seguidores em uma comunidade engajada e pronta para te apoiar.</p>
            </div>
        </div>
    </section>

    <section class="form-section" id="formulario">
        <h2>Garanta sua vaga agora!</h2>
        <p>Preencha o formulário abaixo e receba todos os detalhes do curso.</p>

        <form id="viralForm" action="https://formspree.io/f/xwpwvoew" method="POST">
            <input type="text" name="nome" placeholder="Seu nome completo" required>
            <input type="email" name="email" placeholder="Seu melhor e-mail" required>
            <textarea name="mensagem" rows="4" placeholder="Fale um pouco sobre seus objetivos (opcional)"></textarea>
            <button type="submit">Quero Aprender a Viralizar 🚀</button>
        </form>

        <div class="success-message" id="successMessage">
            ✅ Obrigado! Sua inscrição foi enviada com sucesso. Em breve entraremos em contato!
        </div>

        <div class="error-message" id="errorMessage">
            ❌ Ocorreu um erro ao enviar. Por favor, tente novamente mais tarde.
        </div>
    </section>

    <footer>
        © 2025 Curso Como Viralizar na Internet — Todos os direitos reservados.<br>
        Feito com ❤️ para quem quer brilhar nas redes.
    </footer>

    <script>
        const form = document.getElementById("viralForm");
        const successMsg = document.getElementById("successMessage");
        const errorMsg = document.getElementById("errorMessage");

        form.addEventListener("submit", async (e) => {
            e.preventDefault();
            successMsg.style.display = "none";
            errorMsg.style.display = "none";

            const data = new FormData(form);
            const response = await fetch(form.action, {
                method: form.method,
                body: data,
                headers: { 'Accept': 'application/json' }
            });

            if (response.ok) {
                form.reset();
                successMsg.style.display = "block";
            } else {
                errorMsg.style.display = "block";
            }
        });
    </script>
</body>
</html>
