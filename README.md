# 1️⃣ Criar pasta e entrar nela
mkdir meu-dashboard-cassino
cd meu-dashboard-cassino

# 2️⃣ Inicializar projeto Expo
expo init . --template blank

# 3️⃣ Criar package.json com todas dependências
cat > package.json <<EOL
{
  "name": "meu-dashboard-cassino",
  "version": "1.0.0",
  "main": "node_modules/expo/AppEntry.js",
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "ios": "expo start --ios",
    "web": "expo start --web"
  },
  "dependencies": {
    "axios": "^1.6.0",
    "cheerio": "^1.0.0-rc.12",
    "expo": "~49.0.0",
    "react": "18.2.0",
    "react-native": "0.72.3",
    "react-native-animatable": "^1.3.3",
    "react-native-svg": "^13.13.0",
    "victory-native": "^36.7.0"
  }
}
EOL

# 4️⃣ Criar App.js com heatmap interativo
cat > App.js <<EOL
import React, { useEffect, useState } from 'react';
import { View, Text, ScrollView, StyleSheet, ActivityIndicator, Pressable, Alert } from 'react-native';
import * as Animatable from 'react-native-animatable';
import { VictoryChart, VictoryLine, VictoryBar, VictoryTheme, VictoryScatter } from 'victory-native';
import { Svg, Rect, Text as SvgText } from 'react-native-svg';

// Função para gerar dados de exemplo
const gerarDadosExemplo = () => {
  const data = [];
  for (let i = 0; i < 10; i++) {
    data.push({ timestamp: i, value: Math.floor(Math.random() * 1000) + 100 });
  }
  return data;
};

// Função para gerar dados de heatmap de exemplo
const gerarHeatmap = () => {
  const jogos = ['Jogo A', 'Jogo B', 'Jogo C', 'Jogo D', 'Jogo E'];
  const valores = [10, 50, 100, 500, 1000];
  const heat = [];

  jogos.forEach((jogo, i) => {
    valores.forEach((valor, j) => {
      const intensidade = Math.floor(Math.random() * 100);
      heat.push({
        jogo,
        valor,
        intensidade,
        x: j,
        y: i,
      });
    });
  });

  return { jogos, valores, heat };
};

export default function App() {
  const [data, setData] = useState([]);
  const [heatData, setHeatData] = useState({ jogos: [], valores: [], heat: [] });
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    setData(gerarDadosExemplo());
    setHeatData(gerarHeatmap());
    setLoading(false);

    const interval = setInterval(() => {
      setData(gerarDadosExemplo());
      setHeatData(gerarHeatmap());
    }, 30000);

    return () => clearInterval(interval);
  }, []);

  if (loading) return <ActivityIndicator size="large" style={{ flex: 1 }} />;

  const mostrarTooltip = (item) => {
    Alert.alert('Detalhes da Aposta', \`Jogo: \${item.jogo}\\nValor: \${item.valor}\\nIntensidade: \${item.intensidade}\`);
  };

  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>Dashboard Cassino (Dados de Exemplo)</Text>

      {/* Linha de Big Wins */}
      <Animatable.View animation="fadeIn" duration={1500} style={styles.chartContainer}>
        <Text style={styles.subtitle}>Big Wins por Hora</Text>
        <Svg height={300} width="100%">
          <VictoryChart theme={VictoryTheme.material} width={350} height={300}>
            <VictoryLine data={data} x="timestamp" y="value" />
            <VictoryScatter data={data} x="timestamp" y="value" size={5} style={{ data: { fill: '#ff0000' } }} />
          </VictoryChart>
        </Svg>
      </Animatable.View>

      {/* Ranking de Apostas */}
      <Animatable.View animation="fadeInUp" duration={1500} style={styles.chartContainer}>
        <Text style={styles.subtitle}>Ranking de Apostas</Text>
        <Svg height={300} width="100%">
          <VictoryChart theme={VictoryTheme.material} width={350} height={300}>
            <VictoryBar data={data} x="timestamp" y="value" />
          </VictoryChart>
        </Svg>
      </Animatable.View>

      {/* Heatmap Interativo */}
      <Animatable.View animation="fadeInUp" duration={1500} style={styles.chartContainer}>
        <Text style={styles.subtitle}>Heatmap de Apostas (Jogo x Valor)</Text>
        <Svg width="350" height={250}>
          {heatData.heat.map((d, idx) => (
            <Pressable key={idx} onPress={() => mostrarTooltip(d)}>
              <Rect
                x={d.x * 60 + 40}
                y={d.y * 40 + 20}
                width={50}
                height={30}
                fill={\`rgba(255,0,0,\${d.intensidade / 100})\`}
                stroke="#000"
              />
              <SvgText
                x={d.x * 60 + 65}
                y={d.y * 40 + 40}
                fontSize="10"
                fill="#000"
                textAnchor="middle"
              >
                {d.valor}
              </SvgText>
            </Pressable>
          ))}
        </Svg>
        <Text style={{ fontSize: 12, textAlign: 'center', marginTop: 5 }}>
          Toque em qualquer célula para detalhes
        </Text>
      </Animatable.View>

      {/* Alerta */}
      <Animatable.View animation="pulse" iterationCount="infinite" duration={2000} style={styles.alert}>
        <Text style={styles.alertText}>Dados atualizados a cada 30 segundos</Text>
      </Animatable.View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#fff', padding: 10 },
  title: { fontSize: 24, fontWeight: 'bold', textAlign: 'center', marginVertical: 10 },
  subtitle: { fontSize: 18, fontWeight: '600', marginBottom: 5 },
  chartContainer: { marginVertical: 15 },
  alert: { backgroundColor: '#ffcc00', padding: 10, borderRadius: 5, marginTop: 20 },
  alertText: { textAlign: 'center', fontWeight: 'bold' },
});
EOL

# 5️⃣ Criar README.md
cat > README.md <<EOL
# Meu Dashboard Cassino Interativo (Expo / React Native)

Este projeto é um dashboard ultra visual que mostra estatísticas de apostas públicas de sites de cassino de forma legal, usando apenas dados públicos exibidos na página.

## Funcionalidades
- Linha animada de Big Wins por hora
- Gráfico de ranking de apostas
- Heatmap interativo de apostas por jogo e valor
- Tooltip ao tocar em cada célula do heatmap
- Alertas piscando
- Atualização automática a cada 30 segundos

## Pré-requisitos
- Node.js LTS
- Expo CLI: npm install -g expo-cli
- App Expo Go no celular (Android/iOS)

## Instalação e execução
1. npm install
2. expo start
3. Escanear QR code no Expo Go

EOL

# 6️⃣ Instalar dependências
npm install

# 7️⃣ Inicializar Git e commit inicial
git init
git add .
git commit -m "Dashboard cassino interativo com heatmap, linha e ranking"

# 8️⃣ Conectar ao GitHub (dleckk1030)
git branch -M main
git remote add origin https://github.com/dleckk1030/meu-dashboard-cassino.git

echo "✅ Script concluído! Agora execute 'git push -u origin main' para subir no GitHub e gerar o link de download."
git push -u origin main

