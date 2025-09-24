# Classificador de Dígitos com Redes Neurais 🧠🔢

Este projeto implementa um **classificador de dígitos manuscritos** utilizando **redes neurais artificiais (ANN)** em Python.  
O objetivo é reconhecer dígitos de 0 a 9 a partir de imagens, usando como base o famoso dataset **MNIST**.

---

## 📂 Estrutura do Projeto

- `classificador_de_digitos_com_redes_neurais.ipynb` → Notebook principal com todo o pipeline de treinamento e teste.
- `requirements.txt` → Dependências necessárias (recomendado usar ambiente virtual).
- `README.md` → Documentação do projeto.

---

## ⚙️ Tecnologias Utilizadas

1. **Python 3.10+**  
2. **Bibliotecas principais**:  
   - `numpy`  
   - `matplotlib`  
   - `tensorflow / keras`  
   - `scikit-learn`  

---

## 📊 Resultados Esperados

- O modelo deve atingir uma **acurácia superior a 97%** na base de testes MNIST.  
- Gráficos de treinamento e validação são exibidos no notebook.  
- Matriz de confusão mostra o desempenho detalhado por classe.

---

## 🔮 Próximos Passos

- Implementar **CNNs (Redes Convolucionais)** para melhor desempenho.  
- Testar em datasets alternativos além do MNIST.  
- Exportar o modelo treinado para uso em produção (API Flask/Streamlit).  
