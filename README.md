# RX 580 2048SP & Windows Suite

Script `.bat` para Windows com elevação automática de privilégios de administrador, focado em otimização de sistema/jogos, estabilização da **AMD Radeon RX 580 2048SP**, parada rápida de atualizações/restauração no SSD sem reiniciar, reversão de ajustes e diagnóstico de vídeo e armazenamento.

---

## Como usar

1. Salve o script como `rx580_windows_suite.bat` (codificação UTF-8 / *Todos os arquivos*).
2. Execute o arquivo como **Administrador** (o script solicita elevação via UAC caso não esteja rodando como administrador).
3. Digite o número da opção desejada no menu (`1` a `11`, ou `0` para sair).
4. Reinicie o PC após aplicar ou reverter alterações de registro, serviços, energia ou driver de vídeo (a opção `[4]` atua de forma imediata sem exigir reinicialização).

---

## Estrutura do Menu

### APLICAR

* **`[1]` Otimizar Windows (Modo Ultra - jogos, RAM e `services.msc`)**
  * Pergunta opcionalmente se deseja criar um Ponto de Restauração antes de começar.
  * Desativa telemetria, diagnóstico, serviços pesados/desnecessários (`SysMain`, `WSearch`, `Spooler`, `bthserv`, serviços Xbox, etc.) e tarefas agendadas de manutenção/telemetria.
  * Ajusta plano de energia para Alto Desempenho, desativa hibernação (`powercfg /h off`), reduz atrasos de interface mantendo nitidez visual sem transparência/animações e configura prioridades multimídia/rede.
  * Abre o gerenciador interativo de bloatwares, Chrome (desativa execução em segundo plano e habilita economia de memória/abas) e apps da Store com cálculo estimado de RAM e confirmação `[S/N]`.
* **`[2]` Corrigir tela preta e piscadas (RX 580 2048SP)**
  * Desativa MPO (`OverlayTestMode` = `5` e `OverlayMinFPS` = `0`).
  * Aumenta `TdrDelay` e `TdrDdiDelay` para `60` segundos.
  * Desativa ULPS (`EnableUlps` = `0`) nas chaves da classe de adaptadores de vídeo.
* **`[3]` Executar AMBOS (Otimizar Windows + Corrigir RX 580)**
  * Executa em sequência a rotina `[1]` (Otimização Ultra do Windows) e a rotina `[2]` (Correção da RX 580 2048SP).
* **`[4]` Resolver problemas no SSD (Parar Update e Restauracao)**
  * Encerra `SrTasks.exe`, desativa a Restauração do Sistema no `C:\` e desabilita a tarefa agendada `\Microsoft\Windows\SystemRestore\SR`.
  * Para os serviços `UsoSvc`, `wuauserv`, `bits`, `dosvc` e `TrustedInstaller`.
  * Encerra os processos ativos `TiWorker.exe`, `TrustedInstaller.exe` e `MoUsoCoreWorker.exe`.
  * Remove *shadow copies* antigas no `C:\` com `vssadmin delete shadows /for=c: /all /quiet` para liberar espaço e reduzir picos de disco sem precisar reiniciar.

### REVERTER / RECUPERACAO

* **`[5]` Reverter Otimizacao do Windows**
  * Restaura telemetria padrão, reativa serviços e tarefas agendadas (incluindo Restauração do Sistema e `SR`), reativa hibernação e plano Equilibrado, limpa políticas/ajustes de RAM, Chrome, GameDVR, visual, transparência e widgets.
* **`[6]` Reverter Correcoes da RX 580 2048SP**
  * Remove chaves de MPO (`OverlayTestMode`, `OverlayMinFPS`), restaura parâmetros TDR (`TdrDelay`, `TdrDdiDelay`, `TdrLevel`) e reativa `EnableUlps` (`1`).
* **`[7]` Reverter TUDO (Windows + RX 580)**
  * Executa em sequência a reversão do Windows (`[5]`) e a reversão da RX 580 (`[6]`).
* **`[8]` Reinstalar aplicativos padrao da Store (AppX)**
  * Re-registra pacotes AppX padrão para o usuário atual via `Add-AppxPackage`.
* **`[9]` Abrir Restauracao do Sistema (`rstrui`)**
  * Garante o serviço `VSS` em execução e abre `rstrui.exe`.

### TESTES

* **`[10]` Testar estabilidade da RX 580 2048SP**
  * Lista informações da GPU e do driver (`Win32_VideoController`).
  * Consulta os valores atuais de MPO e TDR no registro.
  * Procura e abre **AMD Adrenalin**, **GPU-Z** e **FurMark** (quando instalados nos caminhos padrão).
  * Consulta eventos recentes (últimos 30 minutos) de erro ou aviso relacionados a vídeo/TDR no log `System`.
* **`[11]` Testar saude e TRIM do SSD**
  * Verifica o status do TRIM (`DisableDeleteNotify`) via `fsutil behavior query DisableDeleteNotify`.
  * Lista os discos físicos (`Get-PhysicalDisk`) com `DeviceId`, `FriendlyName`, `MediaType`, `BusType`, `HealthStatus`, `OperationalStatus` e tamanho em GB.
  * Busca erros e avisos de armazenamento nas últimas 24 horas nos logs `System` e `Microsoft-Windows-StorageSpaces-Driver/Operational`.

### SAIR

* **`[0]` Sair** — Encerra o script.

---

## Avisos e Segurança

* A opção **`[4]`** encerra processos de atualização/instalador (`TiWorker.exe`, `TrustedInstaller.exe`, `MoUsoCoreWorker.exe`) e apaga todas as *shadow copies* do volume `C:\` sem aviso adicional.
* O gerenciador de bloatwares permite remover aplicativos nativos e navegadores/nuvem; verifique o nível de risco e confirme apenas o que você realmente deseja remover.
* Crie um Ponto de Restauração antes de aplicar alterações profundas no sistema.
