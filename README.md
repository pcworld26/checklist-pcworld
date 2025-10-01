# checklist-pcworld
checklist
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guia Visual - Instalação Checklist</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 20px;
            color: #333;
        }
        
        .container {
            max-width: 1000px;
            margin: 0 auto;
            background: white;
            border-radius: 12px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            overflow: hidden;
        }
        
        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 40px;
            text-align: center;
        }
        
        .header h1 {
            font-size: 32px;
            margin-bottom: 10px;
        }
        
        .header p {
            font-size: 18px;
            opacity: 0.9;
        }
        
        .content {
            padding: 40px;
        }
        
        .metodo {
            background: #f8f9fa;
            border-radius: 12px;
            padding: 30px;
            margin-bottom: 30px;
            border-left: 5px solid #667eea;
        }
        
        .metodo h2 {
            color: #667eea;
            font-size: 24px;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .badge {
            background: #25D366;
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
        }
        
        .passo {
            background: white;
            border-radius: 8px;
            padding: 20px;
            margin: 20px 0;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        
        .passo-numero {
            background: #667eea;
            color: white;
            width: 35px;
            height: 35px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 18px;
            margin-bottom: 15px;
        }
        
        .passo h3 {
            color: #333;
            margin-bottom: 15px;
            font-size: 18px;
        }
        
        .passo p {
            color: #666;
            line-height: 1.6;
            margin-bottom: 15px;
        }
        
        .screenshot {
            background: #e9ecef;
            border: 3px dashed #667eea;
            border-radius: 8px;
            padding: 40px;
            text-align: center;
            margin: 15px 0;
            min-height: 200px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }
        
        .screenshot-icon {
            font-size: 60px;
            margin-bottom: 15px;
        }
        
        .screenshot-text {
            color: #667eea;
            font-weight: 600;
            font-size: 16px;
        }
        
        .code-box {
            background: #2d3748;
            color: #48bb78;
            padding: 20px;
            border-radius: 8px;
            font-family: 'Courier New', monospace;
            font-size: 14px;
            overflow-x: auto;
            margin: 15px 0;
        }
        
        .destaque {
            background: #fff3cd;
            border-left: 4px solid #ffc107;
            padding: 15px;
            margin: 15px 0;
            border-radius: 4px;
        }
        
        .destaque strong {
            color: #856404;
        }
        
        .tabs {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        
        .tab {
            padding: 12px 24px;
            background: #e9ecef;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 600;
            transition: all 0.3s;
        }
        
        .tab:hover {
            background: #dee2e6;
        }
        
        .tab.active {
            background: #667eea;
            color: white;
        }
        
        .tab-content {
            display: none;
        }
        
        .tab-content.active {
            display: block;
        }
        
        .video-container {
            position: relative;
            padding-bottom: 56.25%;
            height: 0;
            overflow: hidden;
            border-radius: 8px;
            margin: 20px 0;
        }
        
        .dica {
            background: #d1ecf1;
            border-left: 4px solid #0c5460;
            padding: 15px;
            margin: 15px 0;
            border-radius: 4px;
        }
        
        .ilustracao {
            background: white;
            border: 2px solid #667eea;
            border-radius: 12px;
            padding: 30px;
            margin: 20px 0;
            text-align: center;
        }
        
        .ilustracao-titulo {
            color: #667eea;
            font-size: 18px;
            font-weight: bold;
            margin-bottom: 20px;
        }
        
        .fluxo {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
            margin: 20px 0;
        }
        
        .fluxo-item {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 12px;
            min-width: 150px;
            text-align: center;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
        }
        
        .fluxo-seta {
            font-size: 30px;
            color: #667eea;
        }
        
        @media (max-width: 768px) {
            .content {
                padding: 20px;
            }
            
            .metodo {
                padding: 20px;
            }
            
            .fluxo {
                flex-direction: column;
            }
            
            .fluxo-seta {
                transform: rotate(90deg);
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>📚 Guia Visual Completo</h1>
            <p>Como Salvar e Usar o Checklist PC World</p>
        </div>
        
        <div class="content">
            <!-- Tabs -->
            <div class="tabs">
                <button class="tab active" onclick="mostrarTab(0)">💻 Computador</button>
                <button class="tab" onclick="mostrarTab(1)">📱 Celular Android</button>
                <button class="tab" onclick="mostrarTab(2)">🍎 iPhone</button>
                <button class="tab" onclick="mostrarTab(3)">🌐 Online (Melhor)</button>
            </div>
            
            <!-- TAB 1: COMPUTADOR -->
            <div class="tab-content active" id="tab0">
                <div class="metodo">
                    <h2>💻 Método para Computador <span class="badge">FÁCIL</span></h2>
                    
                    <div class="ilustracao">
                        <div class="ilustracao-titulo">📋 Fluxo do Processo</div>
                        <div class="fluxo">
                            <div class="fluxo-item">1️⃣<br>Copiar Código</div>
                            <div class="fluxo-seta">→</div>
                            <div class="fluxo-item">2️⃣<br>Abrir Bloco de Notas</div>
                            <div class="fluxo-seta">→</div>
                            <div class="fluxo-item">3️⃣<br>Colar e Salvar</div>
                            <div class="fluxo-seta">→</div>
                            <div class="fluxo-item">✅<br>Pronto!</div>
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">1</div>
                        <h3>Copiar o Código HTML</h3>
                        <p>No canto superior direito do checklist (artefato), clique no botão <strong>"&lt;/&gt; Get Code"</strong></p>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">⬆️</div>
                            <div class="screenshot-text">Botão está no canto superior direito</div>
                            <div class="screenshot-text" style="margin-top: 10px;">Parece: [ &lt;/&gt; Get Code ]</div>
                        </div>
                        
                        <p>Depois clique em <strong>"Copy"</strong> para copiar todo o código.</p>
                        
                        <div class="destaque">
                            <strong>💡 Dica:</strong> O código completo tem mais de 400 linhas. Certifique-se de copiar TUDO!
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">2</div>
                        <h3>Abrir o Bloco de Notas</h3>
                        <p><strong>Windows:</strong></p>
                        <div class="screenshot">
                            <div class="screenshot-icon">🔍</div>
                            <div class="screenshot-text">Pressione a tecla Windows</div>
                            <div class="screenshot-text" style="margin-top: 10px;">Digite: "Bloco de Notas" ou "Notepad"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">Pressione Enter</div>
                        </div>
                        
                        <p><strong>Mac:</strong></p>
                        <div class="screenshot">
                            <div class="screenshot-icon">🔍</div>
                            <div class="screenshot-text">Abra o "TextEdit"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">Vá em Formato > Converter para Texto Simples</div>
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">3</div>
                        <h3>Colar o Código</h3>
                        <p>No Bloco de Notas:</p>
                        <div class="screenshot">
                            <div class="screenshot-icon">📋</div>
                            <div class="screenshot-text">Pressione Ctrl + V (Windows)</div>
                            <div class="screenshot-text" style="margin-top: 10px;">ou Command + V (Mac)</div>
                            <div class="screenshot-text" style="margin-top: 10px;">O código inteiro aparecerá</div>
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">4</div>
                        <h3>Salvar o Arquivo</h3>
                        <p>Agora vamos salvar corretamente:</p>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">💾</div>
                            <div class="screenshot-text">1. Clique em "Arquivo" → "Salvar Como"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">2. Nome: <strong>checklist-pcworld.html</strong></div>
                            <div class="screenshot-text" style="margin-top: 10px;">3. Tipo: "Todos os arquivos (*.*)"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">4. Local: Área de Trabalho</div>
                        </div>
                        
                        <div class="destaque">
                            <strong>⚠️ MUITO IMPORTANTE:</strong> O arquivo DEVE terminar com <strong>.html</strong> - Não esqueça!
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">5</div>
                        <h3>Abrir e Usar</h3>
                        <p>Pronto! Agora é só usar:</p>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">🖱️</div>
                            <div class="screenshot-text">Vá até a Área de Trabalho</div>
                            <div class="screenshot-text" style="margin-top: 10px;">Dê duplo clique no arquivo "checklist-pcworld.html"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">Abrirá no navegador (Chrome, Edge, Firefox)</div>
                            <div class="screenshot-text" style="margin-top: 10px; color: #25D366; font-size: 20px;">✅ TODAS AS FUNÇÕES FUNCIONARÃO!</div>
                        </div>
                        
                        <div class="dica">
                            <strong>💡 Dica Pro:</strong> Crie um atalho na barra de tarefas para acesso rápido!
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- TAB 2: ANDROID -->
            <div class="tab-content" id="tab1">
                <div class="metodo">
                    <h2>📱 Método para Android</h2>
                    
                    <div class="ilustracao">
                        <div class="ilustracao-titulo">📲 Fluxo do Processo</div>
                        <div class="fluxo">
                            <div class="fluxo-item">1️⃣<br>Enviar Código</div>
                            <div class="fluxo-seta">→</div>
                            <div class="fluxo-item">2️⃣<br>Salvar no Celular</div>
                            <div class="fluxo-seta">→</div>
                            <div class="fluxo-item">3️⃣<br>Instalar App</div>
                            <div class="fluxo-seta">→</div>
                            <div class="fluxo-item">✅<br>Usar!</div>
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">1</div>
                        <h3>Copiar e Enviar o Código</h3>
                        <p>No computador, copie todo o código e envie para seu celular:</p>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">💬</div>
                            <div class="screenshot-text">Opção A: WhatsApp (envie para você mesmo)</div>
                            <div class="screenshot-text" style="margin-top: 10px;">Opção B: Email para seu email</div>
                            <div class="screenshot-text" style="margin-top: 10px;">Opção C: Google Drive / Dropbox</div>
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">2</div>
                        <h3>Salvar no Celular</h3>
                        <p>No seu celular Android:</p>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">📁</div>
                            <div class="screenshot-text">1. Abra a mensagem/email</div>
                            <div class="screenshot-text" style="margin-top: 10px;">2. Selecione e copie TODO o código</div>
                            <div class="screenshot-text" style="margin-top: 10px;">3. Abra o app "Arquivos" ou "Files"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">4. Crie pasta "PCWorld"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">5. Crie arquivo "checklist.html"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">6. Cole o código e salve</div>
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">3</div>
                        <h3>Instalar App HTML Viewer</h3>
                        <p>Para visualizar o arquivo HTML:</p>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">📲</div>
                            <div class="screenshot-text">1. Abra a Play Store</div>
                            <div class="screenshot-text" style="margin-top: 10px;">2. Pesquise: "HTML Viewer"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">3. Instale um app gratuito</div>
                            <div class="screenshot-text" style="margin-top: 10px;">(Recomendado: "HTML Viewer" by Jae Oh)</div>
                        </div>
                        
                        <div class="dica">
                            <strong>💡 Alternativa:</strong> Você também pode abrir direto no Chrome do celular!
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">4</div>
                        <h3>Abrir e Usar</h3>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">📱</div>
                            <div class="screenshot-text">1. Abra o HTML Viewer</div>
                            <div class="screenshot-text" style="margin-top: 10px;">2. Navegue até a pasta PCWorld</div>
                            <div class="screenshot-text" style="margin-top: 10px;">3. Toque em "checklist.html"</div>
                            <div class="screenshot-text" style="margin-top: 10px; color: #25D366; font-size: 18px;">✅ A CÂMERA FUNCIONARÁ PERFEITAMENTE!</div>
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">5</div>
                        <h3>Criar Atalho na Tela Inicial</h3>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">🏠</div>
                            <div class="screenshot-text">No Chrome: Menu → "Adicionar à tela inicial"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">Terá um ícone como se fosse um app!</div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- TAB 3: IPHONE -->
            <div class="tab-content" id="tab2">
                <div class="metodo">
                    <h2>🍎 Método para iPhone</h2>
                    
                    <div class="passo">
                        <div class="passo-numero">1</div>
                        <h3>Enviar para o iPhone</h3>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">📧</div>
                            <div class="screenshot-text">Envie o código por Email ou iCloud</div>
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">2</div>
                        <h3>Salvar no App Arquivos</h3>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">📁</div>
                            <div class="screenshot-text">1. Abra o app "Arquivos"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">2. Crie pasta "PCWorld"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">3. Cole e salve como "checklist.html"</div>
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">3</div>
                        <h3>Adicionar à Tela Inicial</h3>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">🏠</div>
                            <div class="screenshot-text">1. Abra o arquivo no Safari</div>
                            <div class="screenshot-text" style="margin-top: 10px;">2. Toque no botão "Compartilhar"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">3. "Adicionar à Tela de Início"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">✅ Funcionará como app nativo!</div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- TAB 4: ONLINE -->
            <div class="tab-content" id="tab3">
                <div class="metodo">
                    <h2>🌐 Método Online - GitHub Pages <span class="badge">RECOMENDADO</span></h2>
                    <p style="margin-top: 15px; color: #666; font-size: 16px;">
                        Esta é a MELHOR opção! Funciona em qualquer dispositivo, sempre atualizado e não precisa instalar nada.
                    </p>
                    
                    <div class="ilustracao">
                        <div class="ilustracao-titulo">☁️ Vantagens do Método Online</div>
                        <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin-top: 20px;">
                            <div style="background: #e7f5ff; padding: 15px; border-radius: 8px;">
                                <div style="font-size: 30px; margin-bottom: 10px;">📱</div>
                                <strong>Funciona em qualquer dispositivo</strong>
                            </div>
                            <div style="background: #e7f5ff; padding: 15px; border-radius: 8px;">
                                <div style="font-size: 30px; margin-bottom: 10px;">🔄</div>
                                <strong>Sempre atualizado</strong>
                            </div>
                            <div style="background: #e7f5ff; padding: 15px; border-radius: 8px;">
                                <div style="font-size: 30px; margin-bottom: 10px;">💰</div>
                                <strong>100% Grátis</strong>
                            </div>
                            <div style="background: #e7f5ff; padding: 15px; border-radius: 8px;">
                                <div style="font-size: 30px; margin-bottom: 10px;">🔒</div>
                                <strong>Seguro e confiável</strong>
                            </div>
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">1</div>
                        <h3>Criar Conta no GitHub</h3>
                        <p>Acesse: <strong>github.com</strong></p>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">👤</div>
                            <div class="screenshot-text">1. Clique em "Sign Up" (Cadastrar)</div>
                            <div class="screenshot-text" style="margin-top: 10px;">2. Preencha: Email, Senha, Nome de usuário</div>
                            <div class="screenshot-text" style="margin-top: 10px;">3. Verifique o email</div>
                            <div class="screenshot-text" style="margin-top: 10px;">⏱️ Leva apenas 2 minutos!</div>
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">2</div>
                        <h3>Criar Novo Repositório</h3>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">📦</div>
                            <div class="screenshot-text">1. Clique no botão "+" no canto superior</div>
                            <div class="screenshot-text" style="margin-top: 10px;">2. Selecione "New repository"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">3. Nome: <strong>checklist-pcworld</strong></div>
                            <div class="screenshot-text" style="margin-top: 10px;">4. Marque: "Public"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">5. Marque: "Add a README file"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">6. Clique "Create repository"</div>
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">3</div>
                        <h3>Adicionar o Código</h3>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">📝</div>
                            <div class="screenshot-text">1. Clique em "Add file"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">2. Selecione "Create new file"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">3. Nome do arquivo: <strong>index.html</strong></div>
                            <div class="screenshot-text" style="margin-top: 10px;">4. Cole TODO o código do checklist</div>
                            <div class="screenshot-text" style="margin-top: 10px;">5. Role até o fim e clique "Commit changes"</div>
                        </div>
                        
                        <div class="destaque">
                            <strong>⚠️ Importante:</strong> O arquivo DEVE se chamar <strong>index.html</strong> (com "index" em minúsculo)
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">4</div>
                        <h3>Ativar GitHub Pages</h3>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">⚙️</div>
                            <div class="screenshot-text">1. Clique em "Settings" (Configurações)</div>
                            <div class="screenshot-text" style="margin-top: 10px;">2. No menu lateral, clique em "Pages"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">3. Em "Source", selecione "main"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">4. Clique em "Save"</div>
                            <div class="screenshot-text" style="margin-top: 10px;">⏳ Aguarde 1-2 minutos</div>
                        </div>
                    </div>
                    
                    <div class="passo">
                        <div class="passo-numero">5</div>
                        <h3>Pronto! Seu Link Está Ativo</h3>
                        
                        <div class="screenshot">
                            <div class="screenshot-icon">🎉</div>
                            <div class="screenshot-text">Seu checklist estará disponível em:</div>
                            <div class="code-box" style="margin-top: 15px;">
https://seunome.github.io/checklist-pcworld
                            </div>
                            <div class="screenshot-text" style="margin-top: 15px; color: #25D366; font-size: 18px;">✅ Funciona em QUALQUER dispositivo!</div>
                        </div>
                        
                        <div class="dica">
                            <strong>💡 Use em qualquer lugar:</strong>
                            <br>• Computador: abra no navegador
                            <br>• Celular: adicione à tela inicial como app
                            <br>• Tablet: funciona perfeitamente
                            <br>• Compartilhe o link com sua equipe!
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Dúvidas Frequentes -->
            <div class="metodo" style="margin-top: 40px; border-left-color: #ffc107;">
                <h2 style="color: #ffc107;">❓ Dúvidas Frequentes</h2>
                
                <div class="p
