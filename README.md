Formulário Interativo de Detalhes do Cartão
Um formulário moderno e responsivo de cartão de crédito com validação em tempo real e pré-visualização dinâmica do cartão. Desenvolvido como solução para o desafio do Frontend Mentor.

✨ Funcionalidades
Pré-visualização em Tempo Real - Veja os detalhes do cartão atualizarem enquanto digita

Validação de Formulário - Tratamento completo de erros para todos os campos

Design Responsivo - Perfeito em desktop e dispositivos móveis

Estados Interativos - Estados de hover, focus e erro para todos os elementos

Fluxo de Sucesso - Estado de conclusão com mensagem de confirmação

🛠️ Construído Com
HTML5 - Marcação semântica

CSS3 - Grid, Flexbox, Variáveis Customizadas

JavaScript - Validação de formulário e atualizações em tempo real

Mobile-First - Fluxo de trabalho responsivo

📋 Regras de Validação
Nome do Titular: Obrigatório, apenas letras e espaços

Número do Cartão: 16 dígitos, formatado automaticamente com espaços

Data de Expiração: Mês válido (01-12) e ano futuro

CVC: Exatamente 3 dígitos

🎯 Funcionalidades Principais
Atualizações em Tempo Real
javascript
// Exemplo: Formatação do número do cartão
function formatarNumeroCartao(numero) {
    return numero.replace(/\s/g, '').replace(/(\d{4})/g, '$1 ').trim();
}
Validação de Formulário
Validação de preenchimento dos campos

Verificações de formato específicas

Indicadores visuais de erro

Mensagens de erro compreensivas

🎨 Créditos do Design
Desafio por Frontend Mentor

📝 O Que Aprendi
Técnicas avançadas de validação de formulários

Manipulação de DOM em tempo real

Layouts com CSS Grid e Flexbox

Design responsivo mobile-first

Gerenciamento de eventos e estado com JavaScript

🏆 Desafios Superados
Implementação da formatação automática do número do cartão

Validação complexa de data de expiração

Posicionamento preciso dos elementos nos cartões

Transições suaves entre estados

🤝 Contribuindo
Sinta-se à vontade para fazer um fork deste projeto e enviar pull requests para quaisquer melhorias.

📄 Licença
Este projeto é open source e está disponível sob a Licença MIT.

⭐ Dê uma estrela neste repositório se achou útil!

👩‍💻 Desenvolvido por Fernanda Nogueira

