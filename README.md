O que cada opção faz
[1] Otimizar Windows (Modo Ultra - jogos, RAM e services.msc):
Desativa telemetria, serviços inúteis/pesados do services.msc e tarefas agendadas de manutenção/diagnóstico; aplica plano de energia de alto desempenho, desativa hibernação/inicialização rápida, ajusta SvcHostSplitThresholdInKB, libera working set pontual da RAM, mantém aparência limpa/agradável sem animações pesadas e abre o gerenciador interativo de bloatwares/Chrome (com confirmação, risco e estimativa de RAM baseada no sistema).

[2] Corrigir tela preta e piscadas (RX 580 2048SP):
Desativa o Multi-Plane Overlay (OverlayTestMode = 5), aumenta TdrDelay e TdrDdiDelay para 60 segundos e desativa o EnableUlps nas chaves da placa de vídeo para reduzir quedas de sinal, piscadas e timeouts do driver.

[3] Executar AMBOS (Otimizar Windows + Corrigir RX 580):
Executa em sequência a otimização completa do Windows ([1]) e as correções específicas da RX 580 2048SP ([2]).

[4] Reverter Otimizacao do Windows:
Restaura telemetria, serviços do services.msc, tarefas agendadas, plano de energia Equilibrado, hibernação, registro de memória/svchost, aparência visual, políticas do Chrome e Widgets/Feeds ao padrão do Windows.

[5] Reverter Correcoes da RX 580 2048SP:
Remove os ajustes de registro de MPO, TDR e EnableUlps aplicados à GPU, retornando ao comportamento padrão do sistema/driver.

[6] Reverter TUDO (Windows + RX 580):
Executa em sequência a reversão do Windows ([4]) e a reversão da RX 580 ([5]).

[7] Reinstalar aplicativos padrao da Store (AppX):
Re-registra pacotes AppX padrão disponíveis no sistema para o usuário atual caso algum aplicativo nativo tenha sido removido ou corrompido.

[8] Abrir Restauracao do Sistema (rstrui):
Garante que o serviço de cópia de sombra (VSS) esteja disponível e abre a janela de Restauração do Sistema (rstrui.exe) para voltar a um ponto de restauração anterior.

[9] Testar estabilidade da RX 580 2048SP:
Exibe informações da GPU e do driver, confere valores atuais de MPO/TDR, tenta abrir AMD Adrenalin, GPU-Z e FurMark (se instalados nos caminhos padrão) e consulta o Visualizador de Eventos do Sistema em busca de erros/avisos de vídeo nos últimos 30 minutos.

[0] Sair:
Encerra o script.
