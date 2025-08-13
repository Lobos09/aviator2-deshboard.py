import streamlit as st
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

st.set_page_config(page_title="Aviator Dashboard", layout="wide")

# Título
st.title("Aviator - Painel de Análise Educativa")

# Upload de arquivo
st.sidebar.header("Carregar Dados Históricos")
uploaded_file = st.sidebar.file_uploader("Envie um arquivo CSV com resultados (ex: multiplicadores)", type="csv")

if uploaded_file:
    df = pd.read_csv(uploaded_file)

    st.subheader("Pré-visualização dos Dados")
    st.dataframe(df.head())

    if 'valor' not in df.columns:
        st.error("O arquivo deve conter uma coluna chamada 'valor' com os multiplicadores!")
    else:
        # Estatísticas
        st.subheader("Estatísticas Básicas")
        st.write(f"**Total de rodadas:** {len(df)}")
        st.write(f"**Média dos multiplicadores:** {df['valor'].mean():.2f}x")
        st.write(f"**Máximo:** {df['valor'].max():.2f}x")
        st.write(f"**Mínimo:** {df['valor'].min():.2f}x")

        # Gráfico de linha
        st.subheader("Gráfico de Linha (Histórico)")
        fig, ax = plt.subplots(figsize=(10, 4))
        ax.plot(df['valor'], label='Multiplicador')
        ax.set_xlabel("Rodadas")
        ax.set_ylabel("Multiplicador (x)")
        ax.legend()
        st.pyplot(fig)

        # Histograma
        st.subheader("Distribuição dos Multiplicadores")
        fig2, ax2 = plt.subplots(figsize=(8, 4))
        ax2.hist(df['valor'], bins=30, color='purple', alpha=0.7)
        ax2.set_xlabel("Multiplicador (x)")
        ax2.set_ylabel("Frequência")
        st.pyplot(fig2)

        # Simulação
        st.subheader("Simulação Educativa")
        n_rodadas = st.slider("Número de rodadas simuladas:", 10, 500, 50)
        sim = np.random.choice(df['valor'], size=n_rodadas)
        st.write(f"**Média simulada:** {sim.mean():.2f}x")
        st.line_chart(sim)

else:
    st.info("Envie um arquivo CSV para começar.")

st.sidebar.markdown("---")
st.sidebar.write("**Dica:** Crie um CSV com uma coluna chamada 'valor' contendo os multiplicadores históricos.")
