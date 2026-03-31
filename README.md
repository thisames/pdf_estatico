# 📄 Boleto Estático - GitHub Pages

Este repositório hospeda um boleto bancário simulado em uma página estática no GitHub Pages para usar em testes de **dry run**.

## 🚀 Setup Rápido

### 1. Ativar GitHub Pages

1. Vá para **Settings** → **Pages** no seu repositório
2. Em **Source**, selecione `Deploy from a branch`
3. Escolha a branch **`main`** e pasta **`/ (root)`**
4. Clique em **Save**

A página estará disponível em: `https://<seu-usuario>.github.io/pdf_estatico/`

### 2. Usar no seu Código

Atualize o `paymentLink` em seu dry run com:

```typescript
paymentLink: 'https://<seu-usuario>.github.io/pdf_estatico/boleto%20test.pdf'
```

Exemplo completo no seu código:

```typescript
if (isDryRun) {
  return {
    success: true as const,
    data: {
      success: true,
      functionResponse: {
        pkDeal: 9_999_999,
        pkCharge: 9_999_999,
        paymentLink: 'https://<seu-usuario>.github.io/pdf_estatico/boleto%20test.pdf',
        barcodeNumber: '34191.09008 63571.277308 71444.640008 5 99990000000000',
        // ... resto dos dados
      },
    },
  };
}
```

## 📁 Estrutura do Repositório

```
pdf_estatico/
├── index.html              # Página principal do boleto
├── boleto test.pdf         # Arquivo PDF do boleto
├── README.md               # Este arquivo
└── .github/workflows/
    └── deploy.yml          # Workflow de deploy automático
```

## 🔄 Deploy Automático

O repositório está configurado com GitHub Actions. Cada push para `main` fará deploy automático para GitHub Pages.

## ✅ Checklist

- [ ] Ativar GitHub Pages nas Settings
- [ ] Confirmar que a página está disponível em `https://<seu-usuario>.github.io/pdf_estatico/`
- [ ] Atualizar a URL no código do seu dry run
- [ ] Testar o acesso ao PDF pela URL

## 📝 Notas

- O arquivo PDF é servido com suporte a download e visualização
- A página é totalmente responsiva e funciona em mobile
- Não há custos para hospedar no GitHub Pages

## 🤝 Suporte

Se o deploy demorar, verifique a aba **Actions** no repositório para ver o progresso do workflow.

---

**Status:** ✅ Pronto para usar

