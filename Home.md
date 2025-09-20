<!-- Chosen Palette: Energetic Teal & Orange -->
<!-- Application Structure Plan: A thematic, single-page application designed as an interactive narrative. It starts with a hero section establishing the market size and the core problem (Provimento 74). It then flows into an interactive "Problem vs. Solution" toggle, allowing users to directly compare the pain points of local infrastructure with the benefits of the Cartório Tech cloud solution. This is followed by a "Compliance Checklist" section to address specific regulatory concerns, a "Case Study" to provide social proof, and a final "Call to Action" section. This structure was chosen to guide the user through a logical journey: understanding the problem, exploring the solution, seeing its validation, and knowing the next steps, which is more engaging than a static slide-deck format. -->
<!-- Visualization & Content Choices: Market Data -> Goal: Inform -> Viz: Big Numbers -> Justification: High impact for scale -> Method: HTML/CSS. Problem vs. Solution -> Goal: Compare -> Viz: Interactive Toggle with Cards -> Justification: Direct A/B comparison is highly effective -> Method: JS/HTML/CSS. Compliance Checklist -> Goal: Organize -> Viz: Styled List -> Justification: Clearly maps features to requirements -> Method: HTML/CSS. Case Study Metrics -> Goal: Inform -> Viz: Big Numbers -> Justification: Highlights tangible results -> Method: HTML/CSS. All choices support the interactive and narrative-driven structure of the application. -->
<!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cartório Tech - A Solução em Nuvem para Cartórios</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; }
        .benefit-card { transition: transform 0.3s ease, box-shadow 0.3s ease; }
        .benefit-card:hover { transform: translateY(-10px); box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1); }
        .animate-fade-in {
            animation: fadeIn 0.5s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="bg-slate-50 text-gray-800">

    <header class="bg-[#00A6A6] text-white text-center py-20 px-4">
        <h1 class="text-4xl md:text-6xl font-black tracking-tight">O Futuro dos Cartórios é na Nuvem</h1>
        <p class="mt-4 text-xl max-w-3xl mx-auto">Modernize sua infraestrutura, atenda ao Provimento 74/2018 e reduza custos com a solução completa da Cartório Tech, em parceria com a AWS.</p>
        <a href="#cta" class="mt-8 inline-block bg-[#F26E22] hover:bg-[#BF3B04] text-white font-bold py-3 px-8 rounded-full text-lg transition-transform duration-300 transform hover:scale-105">Comece Agora</a>
    </header>

    <main class="container mx-auto p-4 md:p-8">

        <section id="problema-solucao" class="bg-white rounded-xl shadow-lg p-6 md:p-10 mb-12">
            <h2 class="text-3xl md:text-4xl font-bold text-center text-[#00A6A6] mb-4">A Virada de Chave para os Cartórios</h2>
            <p class="text-lg text-gray-600 text-center max-w-4xl mx-auto mb-10">Compare os custos e riscos da infraestrutura tradicional com a simplicidade e eficiência da nossa solução em nuvem.</p>
            
            <div class="flex justify-center mb-8">
                <div class="relative flex p-1 bg-slate-200 rounded-full">
                    <button id="btn-problema" class="w-full px-6 py-2 rounded-full text-base font-bold transition-colors duration-300 bg-white text-[#BF3B04] shadow">O Problema Local</button>
                    <button id="btn-solucao" class="w-full px-6 py-2 rounded-full text-base font-bold transition-colors duration-300 text-slate-600">A Solução na Nuvem</button>
                </div>
            </div>

            <div id="content-problema">
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 animate-fade-in">
                    <div class="bg-red-50 border-2 border-red-200 p-6 rounded-lg">
                        <h4 class="font-bold text-xl text-red-800">Custo Elevado</h4>
                        <p class="mt-2 text-gray-700">Hardware, manutenção, energia e pessoal especializado.</p>
                    </div>
                    <div class="bg-red-50 border-2 border-red-200 p-6 rounded-lg">
                        <h4 class="font-bold text-xl text-red-800">Vulnerabilidade</h4>
                        <p class="mt-2 text-gray-700">Risco de perda de dados por falhas, desastres ou ataques.</p>
                    </div>
                    <div class="bg-red-50 border-2 border-red-200 p-6 rounded-lg">
                        <h4 class="font-bold text-xl text-red-800">Baixa Disponibilidade</h4>
                        <p class="mt-2 text-gray-700">Operação paralisada durante problemas técnicos.</p>
                    </div>
                    <div class="bg-red-50 border-2 border-red-200 p-6 rounded-lg">
                        <h4 class="font-bold text-xl text-red-800">Complexidade</h4>
                        <p class="mt-2 text-gray-700">Gestão e manutenção exigem conhecimento técnico avançado.</p>
                    </div>
                </div>
            </div>

            <div id="content-solucao" class="hidden">
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 animate-fade-in">
                    <div class="benefit-card bg-teal-50 border-2 border-teal-200 p-6 rounded-lg">
                        <h4 class="font-bold text-xl text-teal-800">Baixo Custo (OPEX)</h4>
                        <p class="mt-2 text-gray-700">Pague apenas pelo que usar, sem investimento em hardware.</p>
                    </div>
                    <div class="benefit-card bg-teal-50 border-2 border-teal-200 p-6 rounded-lg">
                        <h4 class="font-bold text-xl text-teal-800">Alta Disponibilidade</h4>
                        <p class="mt-2 text-gray-700">Operação 24/7 com a robustez da nuvem AWS.</p>
                    </div>
                    <div class="benefit-card bg-teal-50 border-2 border-teal-200 p-6 rounded-lg">
                        <h4 class="font-bold text-xl text-teal-800">Conformidade Total</h4>
                        <p class="mt-2 text-gray-700">Atende ponto a ponto o Provimento 74/2018 do CNJ.</p>
                    </div>
                    <div class="benefit-card bg-teal-50 border-2 border-teal-200 p-6 rounded-lg">
                        <h4 class="font-bold text-xl text-teal-800">Segurança de Ponta</h4>
                        <p class="mt-2 text-gray-700">Proteção com firewalls, criptografia e as melhores práticas da AWS.</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="conformidade" class="bg-white rounded-xl shadow-lg p-6 md:p-10 mb-12">
            <h2 class="text-3xl md:text-4xl font-bold text-center text-[#F26E22] mb-8">Checklist de Conformidade: Provimento 74/2018</h2>
            <p class="text-lg text-gray-600 text-center max-w-4xl mx-auto mb-10">Veja como nossa solução, construída sobre a AWS, atende aos principais requisitos técnicos do CNJ, garantindo sua tranquilidade.</p>
            <div class="max-w-3xl mx-auto space-y-4">
                <div class="flex items-start bg-slate-100 p-4 rounded-lg">
                    <span class="text-2xl text-green-500 mr-4">✓</span>
                    <div>
                        <h4 class="font-bold text-lg">Backup em Nuvem</h4>
                        <p class="text-gray-600">Dados seguros e replicados com Amazon S3 e S3 Glacier.</p>
                    </div>
                </div>
                <div class="flex items-start bg-slate-100 p-4 rounded-lg">
                    <span class="text-2xl text-green-500 mr-4">✓</span>
                    <div>
                        <h4 class="font-bold text-lg">Alta Disponibilidade</h4>
                        <p class="text-gray-600">Servidores sempre online com Amazon EC2 e Elastic Load Balancing.</p>
                    </div>
                </div>
                 <div class="flex items-start bg-slate-100 p-4 rounded-lg">
                    <span class="text-2xl text-green-500 mr-4">✓</span>
                    <div>
                        <h4 class="font-bold text-lg">Segurança de Rede</h4>
                        <p class="text-gray-600">Proteção robusta com firewalls e políticas de acesso da AWS.</p>
                    </div>
                </div>
                <div class="flex items-start bg-slate-100 p-4 rounded-lg">
                    <span class="text-2xl text-green-500 mr-4">✓</span>
                    <div>
                        <h4 class="font-bold text-lg">Banco de Dados Gerenciado</h4>
                        <p class="text-gray-600">Integridade e performance garantidas com Amazon RDS.</p>
                    </div>
                </div>
            </div>
        </section>
        
        <section id="case-sucesso" class="bg-white rounded-xl shadow-lg p-6 md:p-10 mb-12">
            <h2 class="text-3xl md:text-4xl font-bold text-center text-[#00A6A6] mb-8">Transformação Real: Um Case de Sucesso</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
                <div class="text-center md:text-left">
                     <p class="text-lg text-gray-600 mb-6">Um cartório de pequeno porte enfrentava altos custos e complexidade com sua infraestrutura local. Após a migração para a Cartório Tech, os resultados foram imediatos.</p>
                     <blockquote class="bg-slate-100 p-6 rounded-lg italic border-l-4 border-[#F26E22]">
                        <p class="text-gray-700">"Com a Cartório Tech, não só reduzimos nossos custos em 40%, como agora temos a tranquilidade de saber que nossa operação está segura e em total conformidade com o CNJ. A migração foi simples e o suporte é excepcional."</p>
                        <cite class="mt-4 block font-bold text-right">- Tabelião de Cartório Piloto</cite>
                     </blockquote>
                </div>
                <div class="grid grid-cols-2 gap-6 text-center">
                    <div class="bg-teal-50 p-6 rounded-lg shadow-inner">
                        <p class="text-4xl font-black text-[#00A6A6]">-40%</p>
                        <p class="font-bold text-gray-700">Redução de Custo (TCO)</p>
                    </div>
                    <div class="bg-teal-50 p-6 rounded-lg shadow-inner">
                        <p class="text-4xl font-black text-[#00A6A6]">100%</p>
                        <p class="font-bold text-gray-700">Conformidade com o CNJ</p>
                    </div>
                     <div class="bg-teal-50 p-6 rounded-lg shadow-inner">
                        <p class="text-4xl font-black text-[#00A6A6]">+8h</p>
                        <p class="font-bold text-gray-700">Horas/Mês Economizadas</p>
                    </div>
                     <div class="bg-teal-50 p-6 rounded-lg shadow-inner">
                        <p class="text-4xl font-black text-[#00A6A6]">0</p>
                        <p class="font-bold text-gray-700">Minutos de Inatividade</p>
                    </div>
                </div>
            </div>
        </section>

    </main>
    
    <footer id="cta" class="text-center py-16 bg-gray-800 text-white px-4">
        <h2 class="text-3xl md:text-4xl font-bold">O Futuro do seu Cartório Começa Agora.</h2>
        <p class="mt-4 text-lg max-w-2xl mx-auto">Dê o próximo passo para a modernização. Entre em contato conosco para uma avaliação gratuita e descubra como podemos transformar a sua infraestrutura de TI.</p>
        <div class="mt-8 flex flex-col sm:flex-row justify-center items-center gap-4">
            <a href="mailto:contato@cartoriotech.com.br" class="w-full sm:w-auto bg-[#F26E22] hover:bg-[#BF3B04] text-white font-bold py-3 px-8 rounded-full text-lg transition-transform duration-300 transform hover:scale-105">Agendar Demonstração</a>
            <a href="tel:+5511989898989" class="w-full sm:w-auto bg-transparent border-2 border-white hover:bg-white hover:text-gray-800 text-white font-bold py-3 px-8 rounded-full text-lg transition-colors duration-300">Ligue para Nós</a>
        </div>
    </footer>

    <script>
        const btnProblema = document.getElementById('btn-problema');
        const btnSolucao = document.getElementById('btn-solucao');
        const contentProblema = document.getElementById('content-problema');
        const contentSolucao = document.getElementById('content-solucao');

        btnProblema.addEventListener('click', () => {
            contentProblema.classList.remove('hidden');
            contentSolucao.classList.add('hidden');
            btnProblema.classList.add('bg-white', 'text-[#BF3B04]', 'shadow');
            btnProblema.classList.remove('text-slate-600');
            btnSolucao.classList.remove('bg-white', 'text-[#BF3B04]', 'shadow');
            btnSolucao.classList.add('text-slate-600');
        });

        btnSolucao.addEventListener('click', () => {
            contentSolucao.classList.remove('hidden');
            contentProblema.classList.add('hidden');
            btnSolucao.classList.add('bg-white', 'text-[#BF3B04]', 'shadow');
            btnSolucao.classList.remove('text-slate-600');
            btnProblema.classList.remove('bg-white', 'text-[#BF3B04]', 'shadow');
            btnProblema.classList.add('text-slate-600');
        });
    </script>
</body>
</html>

