# Jarvis • voz brasileira para o Skydive

Ouça as respostas do Skydive no Mac. O Jarvis fica na barra de menus e lê em voz alta o resumo que o Skydive digita em uma pequena janela. A síntese acontece no Mac. Este é um fork independente de [plazatm/skydive-jarvis-voice](https://github.com/plazatm/skydive-jarvis-voice), sob [licença MIT](LICENSE).

## Instalação rápida

Use um Mac com Apple Silicon, macOS 26 ou superior, ChatGPT com Skydive e as ferramentas de linha de comando do Xcode. Se faltar o compilador, execute `xcode-select --install` e aguarde a instalação.

```sh
git clone https://github.com/luisdemarchi/skydive-jarvis-voice.git
cd skydive-jarvis-voice
sh jarvis/build.sh --install
open ~/Applications/Jarvis.app
```

O instalador substitui uma instalação anterior de Jarvis.app. A voz padrão **Luciana** usa o macOS e dispensa Python, chave de API e download de modelos. Se faltar uma voz, instale-a em Ajustes do Sistema → Acessibilidade → Leitura e Fala. Para listar as opções brasileiras, execute `say -v '?' | grep pt_BR`.

1. Clique no ícone de onda do Jarvis na barra de menus e selecione **Voz → Testar voz**.
2. Escolha a voz e a velocidade de 75% a 150%. O app guarda as escolhas. Marque **Abrir ao iniciar sessão** para iniciar com o Mac.
3. Abra a barra com **Control + Option + J**, digite “Bom dia!” e pressione Return. **Control + Option + ponto** interrompe a fala e limpa a fila. Esc fecha a barra sem falar.
4. No ChatGPT, abra as configurações do Skydive e acrescente o bloco abaixo às instruções personalizadas. Preserve as demais instruções.

## Instruções para o Skydive

```text
Responda em português brasileiro. Para cada resposta, fale também um resumo de uma ou duas frases naturais, começando pelo resultado.
Pressione Control + Option + J e confirme que a barra do Jarvis apareceu e está com o foco. Só então digite o resumo nela e pressione Return. Aguarde o aviso “Jarvis falando” desaparecer antes da próxima ação.
Se a barra não abrir, não digite em outro aplicativo. Informe o problema na tela.
Deixe senhas, códigos, dados pessoais, caminhos, links e detalhes técnicos apenas na tela. Nunca leia informações confidenciais em voz alta.
Se eu pedir silêncio, pressione Control + Option + ponto e suspenda a fala até eu pedir para retomá-la.
```

Teste dizendo “Quanto é seis vezes sete?”. Você deve ouvir a resposta depois que a barra fechar. Se o teste manual funcionar e o automático falhar, confira o foco e as instruções. A integração depende de o Skydive seguir esses passos. O Jarvis não captura automaticamente as respostas.

## Dora neural opcional

Para usar a voz brasileira pf_dora do Kokoro, mantenha o repositório no local onde compilou o app. Na raiz do projeto, com Python 3.13 instalado, execute os comandos abaixo. Eles baixam dependências e modelos de terceiros.

```sh
python3.13 -m venv .venv-tts
.venv-tts/bin/python -m pip install kokoro-onnx sounddevice
mkdir -p models/tts
base=https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.1
for arquivo in kokoro-v1.0.onnx voices-v1.0.bin; do
  curl -fL "$base/$arquivo" -o "models/tts/$arquivo" || exit 1
done
```

Reabra o menu **Voz** e escolha **Dora (Kokoro)**. O modelo carrega a cada fala, o que pode causar atraso. Se a síntese neural falhar, o app tenta usar Luciana. As ferramentas Python originais de linha de comando mantêm suas próprias configurações de idioma.

## Permissões e privacidade

O Skydive precisa das permissões de tela, controle e microfone. O Jarvis usa Acessibilidade para observar o estado do painel e tentar interromper a escuta por inatividade. A barra manual funciona separadamente. O monitoramento depende dos rótulos da interface e pode falhar após atualizações. Confira se a escuta realmente parou. Interromper a fala do Jarvis não desliga o microfone do Skydive.

A última fala fica em memória para repetição. A síntese local não altera o processamento nem os limites de uso do ChatGPT. Para remover o app, desmarque a abertura ao iniciar, encerre o Jarvis e mova Jarvis.app para o Lixo.
