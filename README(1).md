# Braço Robótico Inteligente

Projeto de TCC em **Engenharia de Automação de Processos**, na [UniÚnica](https://uniunica.edu.br). A proposta é construir um braço robótico de baixo custo, com peças impressas em 3D, visão computacional, comandos de voz e processamento local de inteligência artificial.

> **Status:** em fase de planejamento e validação dos componentes e da estrutura mecânica.

## Objetivo

Investigar como um sistema de IA local pode ajudar o braço a perceber o ambiente e executar tarefas simples com segurança. A demonstração principal prevista é identificar e pegar um objeto por comando de voz.

## Base mecânica

- **Braço:** [Fully Functional 5 DOF Robot Arm](https://makerworld.com/pt/models/2911009-fully-functional-5-dof-robot-arm#profileId-3255792)
- **Adaptadores dos servos:** [STS3215 Mount](https://makerworld.com/pt/models/3292753-sts-3215-mount)
- **Impressora disponível:** Creality Ender-3 V3 KE; PETG é o material inicialmente considerado para as peças estruturais.

## Componentes previstos

| Qtd. | Componente | Uso previsto |
|---:|---|---|
| 3 | Feetech STS3215, versão 12 V | Articulações do braço |
| 1 | Micro servo SG90 | Garra |
| 1 | Motor de passo NEMA 17 | Rotação da base |
| 1 | ESP32 DevKit | Controle dos motores e periféricos |
| 1 | Waveshare Bus Servo Adapter (A) | Interface serial dos STS3215 |
| 1 | Driver DRV8825 | Controle do NEMA 17 |
| 1 | Fonte 12 V, 15 A | Alimentação principal, dimensionamento preliminar |
| 1 | Conversor buck 12 V para 5 V | Alimentação do SG90 e da eletrônica, a confirmar |
| 1 | Sensor de fim de curso | Referenciamento da base |
| 1 | Botão de emergência e fusível | Segurança e proteção elétrica |
| 1 | Anel de giro de alumínio de 6 pol. | Apoio da base |
| 3 | Adaptadores impressos para STS3215 | Fixação dos servos |
| — | Rolamentos, parafusos, cabos e acopladores | Montagem |
| 1 conjunto | Computador, câmera USB, microfone e alto-falante | Processamento, visão e interação por voz |

A lista é preliminar. O braço de referência é descrito como 5 DOF, mas a configuração atual prevê três STS3215, um motor de passo e um SG90. A quantidade e a função de cada atuador precisam ser conferidas no CAD antes de fechar a lista de materiais. Também é necessário validar corrente de pico, alimentação, torque nas juntas e carga útil; o torque de bloqueio do servo não representa torque contínuo nem confirma a carga que o braço poderá levantar.

Os STS3215 usam barramento serial; o SG90 pode ser comandado por PWM do ESP32. A compatibilidade da interface Waveshare, do ESP32 e da biblioteca de controle ainda precisa ser verificada na implementação.

## Arquitetura proposta

```mermaid
flowchart TD
    U[Usuário: comando de voz] --> PC
    CAM[Câmera] --> PC
    MIC[Microfone] --> PC
    PC[Computador: IA, voz, visão e planejamento] -->|USB ou Wi-Fi| ESP[ESP32]
    ESP --> BUS[Interface serial] --> STS[Servos STS3215]
    ESP --> DRV[DRV8825] --> NEMA[NEMA 17]
    ESP --> PWM[PWM] --> SG[SG90 da garra]
    STS --> ARM[Braço robótico]
    NEMA --> ARM
    SG --> ARM
    ARM -->|imagem do ambiente| CAM
    PC --> SPK[Alto-falante]
```

A IA pode sugerir tarefas, mas um controlador com regras definidas deve validar os movimentos, os limites e as condições de segurança antes de acionar os motores.

## Software em avaliação

| Tecnologia | Uso previsto |
|---|---|
| Python e C/C++ | Aplicação e firmware do ESP32 |
| Ollama | Execução local do modelo de linguagem |
| Whisper e Piper TTS | Reconhecimento e síntese de voz |
| OpenCV e YOLO | Visão computacional e detecção de objetos |
| IKPy | Apoio à cinemática inversa |
| Feetech SDK | Comunicação com os servos, após validar compatibilidade |
| SQLite | Histórico local de tarefas |

## Etapas

1. Conferir o CAD, os graus de liberdade, os encaixes e a lista de materiais.
2. Imprimir peças de teste e validar os adaptadores dos servos.
3. Montar e calibrar o braço, começando pelo controle manual e pelos limites de segurança.
4. Integrar câmera, visão computacional e comandos de voz.
5. Avaliar a demonstração de identificação e coleta de objetos e documentar os resultados.

## Título provisório do TCC

**Desenvolvimento de um braço robótico de baixo custo integrado à inteligência artificial local, visão computacional e comandos de voz.**

## Referências

- [Braço Zalan 5 DOF — MakerWorld](https://makerworld.com/pt/models/2911009-fully-functional-5-dof-robot-arm#profileId-3255792)
- [Adaptador STS3215 — MakerWorld](https://makerworld.com/pt/models/3292753-sts-3215-mount)
- [Feetech STS3215 — Waveshare](https://www.waveshare.com/product/modules/motors-servos/st3215-servo.htm)
- [Waveshare Bus Servo Adapter (A)](https://www.waveshare.com/wiki/Bus_Servo_Adapter_%28A%29)

Antes de redistribuir arquivos mecânicos ou modificações, confira a licença e os créditos exigidos pelos autores originais.

---

<p align="center">
  <strong>Leandro Nazareth</strong><br>
  <sub>Engenharia de Automação de Processos · <a href="https://uniunica.edu.br">UniÚnica</a></sub><br>
  <sub>Robótica, visão computacional e inteligência artificial local</sub>
</p>
