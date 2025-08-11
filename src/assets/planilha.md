## 📊 Planilha de Estimativa de Custos Mensais — AWS (Simulação)

| Serviço AWS            | Descrição do Uso Simulado                          | Quantidade Mensal         | Custo Estimado (USD) |
|------------------------|----------------------------------------------------|----------------------------|-----------------------|
| Amazon S3              | Hospedagem de site estático (HTML, CSS, imagens)  | 50 GB armazenados + 100k requisições | $2.50                |
| Amazon CloudFront      | Distribuição via CDN                              | 100 GB transferidos        | $8.00                |
| Amazon API Gateway     | Chamadas de API REST                              | 1 milhão de requisições    | $3.50                |
| AWS Lambda             | Funções de backend (compra, login, etc.)          | 1 milhão de invocações / 400 mil GB-s | $6.00                |
| Amazon DynamoDB        | Banco de dados NoSQL                              | 25 GB armazenados + 1 milhão leituras/escritas | $10.00               |
| Amazon Cognito         | Autenticação de usuários                          | 5 mil usuários ativos      | $0.00 (dentro do free tier) |
| Amazon CloudWatch      | Logs e métricas de Lambda                         | 5 GB de logs + 100 métricas customizadas | $3.00                |
| AWS Route 53           | Gerenciamento de domínio                          | 1 domínio + 1 milhão queries | $0.50                |
| **Total Estimado**     |                                                    |                            | **$33.50**            |

---

### 💡 Observações

- Os valores são **simulados** com base em preços públicos da AWS (região São Paulo ou Virgínia).
- Muitos serviços têm **camadas gratuitas** que ajudam a reduzir custos nos primeiros meses.
- O custo pode variar conforme o tráfego, volume de dados e número de usuários.
- Para ambientes de produção com alto tráfego, o custo pode subir proporcionalmente.

---


