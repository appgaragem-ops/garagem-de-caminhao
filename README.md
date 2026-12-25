# Garagem — demonstração de gestão de frota

Protótipo web responsivo baseado na especificação fornecida. Inclui painel, cadastros locais de veículos, peças, fornecedores e ordens de serviço, busca, indicadores e exportação JSON. Os dados iniciais são fictícios e são persistidos no localStorage do navegador.

## Executar

Requer Node.js 20 ou superior.

```bash
npm install
npm run dev
```

Para gerar os arquivos estáticos, execute `npm run build`. O roteamento usa hash para suportar atualização em hospedagem estática. Configure a base do Vite antes de publicar em um subdiretório do GitHub Pages.

## Limitações importantes

Isto é uma demonstração e não está pronta para operação real. Não há autenticação, Firebase, autorização por papéis, compartilhamento multiusuário, compras, lotes, movimentações transacionais, planos preventivos, garantias ou pagamentos. O saldo de peças é apenas demonstrativo. O custo informado na OS não é uma apuração contábil. Os gráficos ilustrativos não representam dados reais. Não insira dados pessoais ou confidenciais. A exportação JSON é apenas uma cópia local, não um backup validado nem uma rotina de restauração.

A implantação operacional exige a implementação e testes de segurança e consistência descritos na especificação, configuração de um projeto Firebase e validação dos processos de negócio.
