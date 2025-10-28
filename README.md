<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pesquisa - Problemas de Mandaguari</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100%;
            padding: 20px;
        }

        html {
            height: 100%;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #3a7bd5 0%, #2c5aa0 100%);
            color: white;
            padding: 40px 30px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .header::before {
            content: '📍';
            position: absolute;
            font-size: 120px;
            opacity: 0.1;
            top: -20px;
            right: -20px;
        }

        .header h1 {
            font-size: 2.2em;
            margin-bottom: 15px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.1em;
            opacity: 0.95;
            max-width: 600px;
            margin: 0 auto;
        }

        .city-badge {
            display: inline-block;
            background: rgba(255,255,255,0.2);
            padding: 8px 20px;
            border-radius: 20px;
            margin-top: 15px;
            font-size: 0.9em;
        }

        .content {
            padding: 40px 30px;
        }

        .section {
            margin-bottom: 40px;
        }

        .section-title {
            font-size: 1.5em;
            color: #2c5aa0;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .question-card {
            background: #f8f9fa;
            border-left: 4px solid #4CAF50;
            padding: 20px;
            margin-bottom: 20px;
            border-radius: 8px;
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .question-card:hover {
            transform: translateX(5px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }

        .question-label {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.1em;
            color: #333;
            margin-bottom: 12px;
            font-weight: 600;
        }

        .question-icon {
            font-size: 1.5em;
        }

        .input-field {
            width: 100%;
            padding: 15px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 1em;
            font-family: inherit;
            transition: border-color 0.3s;
        }

        .input-field:focus {
            outline: none;
            border-color: #3a7bd5;
            background: #f0f7ff;
        }

        textarea.input-field {
            min-height: 100px;
            resize: vertical;
        }

        .ideas-box {
            background: linear-gradient(135deg, #4CAF50 0%, #45a049 100%);
            color: white;
            padding: 30px;
            border-radius: 12px;
            margin-top: 30px;
        }

        .ideas-box h3 {
            font-size: 1.4em;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .inspiration-text {
            font-style: italic;
            opacity: 0.9;
            margin-top: 15px;
            padding: 15px;
            background: rgba(255,255,255,0.1);
            border-radius: 8px;
            border-left: 3px solid rgba(255,255,255,0.5);
        }

        .submit-btn {
            background: linear-gradient(135deg, #4CAF50 0%, #45a049 100%);
            color: white;
            border: none;
            padding: 18px 50px;
            font-size: 1.2em;
            border-radius: 50px;
            cursor: pointer;
            display: block;
            margin: 30px auto;
            box-shadow: 0 4px 15px rgba(76, 175, 80, 0.4);
            transition: transform 0.2s, box-shadow 0.2s;
            font-weight: 600;
        }

        .submit-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(76, 175, 80, 0.5);
        }

        .submit-btn:active {
            transform: translateY(0);
        }

        .footer {
            background: #2c3e50;
            color: white;
            padding: 30px;
            text-align: center;
        }

        .footer h4 {
            font-size: 1.2em;
            margin-bottom: 10px;
        }

        .footer p {
            opacity: 0.8;
            margin: 5px 0;
        }

        .team-icons {
            margin-top: 15px;
            font-size: 1.5em;
            letter-spacing: 10px;
        }

        .slogan {
            background: #4CAF50;
            color: white;
            padding: 15px;
            text-align: center;
            font-size: 1.1em;
            font-weight: 600;
        }

        .success-message {
            display: none;
            background: #4CAF50;
            color: white;
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            margin: 20px 0;
            font-size: 1.1em;
        }

        .success-message.show {
            display: block;
            animation: slideDown 0.5s ease;
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .results-section {
            background: #f8f9fa;
            padding: 40px 30px;
            margin: 0 -30px;
        }

        .participant-counter {
            text-align: center;
            margin-bottom: 40px;
        }

        .participant-counter h3 {
            color: #2c5aa0;
            font-size: 1.4em;
            margin-bottom: 20px;
        }

        .counter-display {
            background: white;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            display: inline-block;
        }

        .counter-number {
            font-size: 3em;
            font-weight: bold;
            color: #4CAF50;
            display: block;
            line-height: 1;
        }

        .counter-label {
            color: #666;
            font-size: 1.1em;
        }

        .chart-section {
            text-align: center;
        }

        .chart-section h3 {
            color: #2c5aa0;
            font-size: 1.4em;
            margin-bottom: 30px;
        }

        .chart-container {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 40px;
            flex-wrap: wrap;
        }

        .pie-chart {
            filter: drop-shadow(0 4px 8px rgba(0,0,0,0.1));
            transition: all 0.5s ease;
        }

        .chart-legend {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .legend-item {
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 1.1em;
            padding: 8px 0;
            transition: all 0.3s ease;
        }

        .legend-color {
            width: 20px;
            height: 20px;
            border-radius: 4px;
            flex-shrink: 0;
        }

        .online-indicator {
            background: #4CAF50;
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 0.9em;
            display: inline-block;
            margin-bottom: 20px;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { opacity: 1; }
            50% { opacity: 0.7; }
            100% { opacity: 1; }
        }

        .demo-notice {
            background: #fff3cd;
            border: 1px solid #ffeaa7;
            color: #856404;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
            font-size: 0.9em;
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 1.6em;
            }
            
            .content {
                padding: 30px 20px;
            }
            
            .section-title {
                font-size: 1.3em;
            }

            .results-section {
                margin: 0 -20px;
                padding: 30px 20px;
            }

            .chart-container {
                flex-direction: column;
                gap: 20px;
            }

            .pie-chart {
                width: 250px;
                height: 250px;
            }

            .counter-number {
                font-size: 2.5em;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header class="header">
            <h1>🗺️ Mandaguari em Foco</h1>
            <p>Queremos ouvir a população e construir juntos soluções para a nossa cidade!</p>
            <div class="city-badge">📍 Mandaguari, Paraná</div>
        </header>

        <div class="content">
            <div class="success-message" id="successMessage">
                ✅ Obrigado pela sua participação! Sua opinião é muito importante para melhorar Mandaguari!
            </div>

            <form id="surveyForm">
                <section class="section">
                    <h2 class="section-title">📋 Conte-nos sobre os problemas</h2>
                    
                    <div class="question-card">
                        <label class="question-label">
                            <span class="question-icon">🚧</span>
                            <span>1. Qual é o principal problema da cidade?</span>
                        </label>
                        <input type="text" class="input-field" name="problem1" placeholder="Ex: Buracos nas ruas, falta de iluminação..." required>
                    </div>

                    <div class="question-card">
                        <label class="question-label">
                            <span class="question-icon">🏥</span>
                            <span>2. E o segundo maior problema?</span>
                        </label>
                        <input type="text" class="input-field" name="problem2" placeholder="Ex: Atendimento na saúde, segurança..." required>
                    </div>

                    <div class="question-card">
                        <label class="question-label">
                            <span class="question-icon">🎓</span>
                            <span>3. E o terceiro maior problema?</span>
                        </label>
                        <input type="text" class="input-field" name="problem3" placeholder="Ex: Qualidade da educação, transporte público..." required>
                    </div>
                </section>

                <section class="section">
                    <div class="ideas-box">
                        <h3>💡 O que podemos fazer para melhorar Mandaguari?</h3>
                        <textarea class="input-field" name="solutions" placeholder="Compartilhe suas ideias e sugestões de soluções..." required style="background: white; color: #333;"></textarea>
                        <div class="inspiration-text">
                            "Pequenas ações geram grandes mudanças."<br>
                            "Ouvir a comunidade é o primeiro passo para transformar."
                        </div>
                    </div>
                </section>

                <button type="submit" class="submit-btn">Enviar Respostas ✨</button>
            </form>
        </div>

        <div class="results-section">
            <div class="online-indicator">🟢 Dados atualizados em tempo real</div>
            
            <div class="demo-notice">
                <strong>💡 Demonstração:</strong> Este é um sistema funcional que simula dados reais. Em uma implementação completa, os dados seriam salvos em um banco de dados online.
            </div>

            <div class="participant-counter">
                <h3>📊 Participantes da Pesquisa</h3>
                <div class="counter-display">
                    <span class="counter-number" id="participantCount">0</span>
                    <span class="counter-label">pessoas já participaram</span>
                </div>
            </div>

            <div class="chart-section">
                <h3>📈 Principais Temas Identificados</h3>
                <div class="chart-container">
                    <svg class="pie-chart" id="pieChart" viewBox="0 0 200 200" width="300" height="300">
                        <!-- Os círculos serão atualizados dinamicamente -->
                    </svg>
                    
                    <div class="chart-legend" id="chartLegend">
                        <!-- A legenda será atualizada dinamicamente -->
                    </div>
                </div>
            </div>
        </div>

        <div class="slogan">
            🌱 Juntos por uma Mandaguari melhor 🌱
        </div>

        <footer class="footer">
            <h4>Pesquisa realizada por:</h4>
            <p><strong>Derick, Luis, Gabriel, José, Leonardo</strong></p>
            <p>Estudantes do Colégio Estadual José Luiz Gori – 1°TDS</p>
            <div class="team-icons">✏️📚💻</div>
        </footer>
    </div>

    <script>
        // Sistema de armazenamento local (simula banco de dados online)
        class SurveyData {
            constructor() {
                this.storageKey = 'mandaguari_survey_data';
                this.categories = {
                    'infraestrutura': { name: 'Infraestrutura', color: '#3a7bd5', keywords: ['rua', 'buraco', 'asfalto', 'iluminação', 'água', 'esgoto', 'transporte'] },
                    'saude': { name: 'Saúde', color: '#4CAF50', keywords: ['hospital', 'saúde', 'médico', 'posto', 'atendimento', 'remédio'] },
                    'seguranca': { name: 'Segurança', color: '#FF9800', keywords: ['segurança', 'violência', 'roubo', 'polícia', 'crime', 'droga'] },
                    'educacao': { name: 'Educação', color: '#E91E63', keywords: ['escola', 'educação', 'professor', 'ensino', 'creche', 'faculdade'] },
                    'outros': { name: 'Outros', color: '#9C27B0', keywords: [] }
                };
                this.loadData();
            }

            loadData() {
                const stored = localStorage.getItem(this.storageKey);
                if (stored) {
                    this.data = JSON.parse(stored);
                } else {
                    this.data = {
                        totalParticipants: 0,
                        responses: [],
                        categoryCounts: {
                            infraestrutura: 0,
                            saude: 0,
                            seguranca: 0,
                            educacao: 0,
                            outros: 0
                        }
                    };
                }
            }

            saveData() {
                localStorage.setItem(this.storageKey, JSON.stringify(this.data));
            }

            categorizeResponse(text) {
                const lowerText = text.toLowerCase();
                for (const [key, category] of Object.entries(this.categories)) {
                    if (key === 'outros') continue;
                    for (const keyword of category.keywords) {
                        if (lowerText.includes(keyword)) {
                            return key;
                        }
                    }
                }
                return 'outros';
            }

            addResponse(responses) {
                this.data.totalParticipants++;
                this.data.responses.push({
                    timestamp: new Date().toISOString(),
                    ...responses
                });

                // Categorizar problemas
                const problems = [responses.problem1, responses.problem2, responses.problem3];
                problems.forEach(problem => {
                    const category = this.categorizeResponse(problem);
                    this.data.categoryCounts[category]++;
                });

                this.saveData();
                this.updateDisplay();
            }

            updateDisplay() {
                // Atualizar contador
                document.getElementById('participantCount').textContent = this.data.totalParticipants;

                // Atualizar gráfico
                this.updateChart();
            }

            updateChart() {
                const total = Object.values(this.data.categoryCounts).reduce((a, b) => a + b, 0);
                if (total === 0) {
                    document.getElementById('pieChart').innerHTML = '<text x="100" y="100" text-anchor="middle" fill="#666" font-size="14">Aguardando dados...</text>';
                    document.getElementById('chartLegend').innerHTML = '<div style="color: #666; font-style: italic;">Nenhuma resposta ainda</div>';
                    return;
                }

                let currentOffset = 0;
                const circumference = 2 * Math.PI * 80; // raio = 80
                let chartHTML = '';
                let legendHTML = '';

                // Filtrar categorias com dados
                const activeCategories = Object.entries(this.data.categoryCounts)
                    .filter(([key, count]) => count > 0)
                    .sort(([,a], [,b]) => b - a); // ordenar por quantidade

                activeCategories.forEach(([key, count]) => {
                    const percentage = (count / total) * 100;
                    const strokeLength = (percentage / 100) * circumference;
                    const category = this.categories[key];

                    chartHTML += `
                        <circle cx="100" cy="100" r="80" fill="none" 
                                stroke="${category.color}" stroke-width="40" 
                                stroke-dasharray="${strokeLength} ${circumference}" 
                                stroke-dashoffset="${-currentOffset}" 
                                transform="rotate(-90 100 100)"/>
                    `;

                    legendHTML += `
                        <div class="legend-item">
                            <div class="legend-color" style="background: ${category.color};"></div>
                            <span>${category.name} (${Math.round(percentage)}% - ${count} menções)</span>
                        </div>
                    `;

                    currentOffset += strokeLength;
                });

                document.getElementById('pieChart').innerHTML = chartHTML;
                document.getElementById('chartLegend').innerHTML = legendHTML;
            }
        }

        // Inicializar sistema
        const surveySystem = new SurveyData();
        surveySystem.updateDisplay();

        // Formulário
        document.getElementById('surveyForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const formData = new FormData(this);
            const responses = {
                problem1: formData.get('problem1'),
                problem2: formData.get('problem2'),
                problem3: formData.get('problem3'),
                solutions: formData.get('solutions')
            };
            
            // Salvar resposta no sistema
            surveySystem.addResponse(responses);
            
            const successMsg = document.getElementById('successMessage');
            successMsg.classList.add('show');
            
            this.reset();
            
            window.scrollTo({ top: 0, behavior: 'smooth' });
            
            setTimeout(() => {
                successMsg.classList.remove('show');
            }, 5000);

            // Animação do contador
            const counter = document.getElementById('participantCount');
            counter.style.transform = 'scale(1.2)';
            counter.style.color = '#FF9800';
            setTimeout(() => {
                counter.style.transform = 'scale(1)';
                counter.style.color = '#4CAF50';
            }, 300);
        });

        const inputs = document.querySelectorAll('.input-field');
        inputs.forEach(input => {
            input.addEventListener('focus', function() {
                this.parentElement.style.transform = 'scale(1.02)';
            });
            
            input.addEventListener('blur', function() {
                this.parentElement.style.transform = 'scale(1)';
            });
        });
    </script>

    <!-- 
    Comandos para configurar o repositório Git:
    
    echo "# mandaguari-em-foco." >> README.md 
    git init 
    git add README.md 
    git commit -m "primeiro commit" 
    git branch -M main 
    git remote add origin https://github.com/gnascimento18-crypto/mandaguari-em-foco..git
    git push -u origin main
    -->
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'99567675f44ab559',t:'MTc2MTYxMjg3NS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
