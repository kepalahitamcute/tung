import { useState } from 'react';
import { SafeAreaView, View, Text, Pressable, StyleSheet, StatusBar } from 'react-native';

const TOTAL = 10;
const C = { bg: '#2B2D6E', card: '#3B3E8F', sun: '#FFD23F', ok: '#3DDC97', bad: '#FF6B6B', text: '#FFFFFF' };

const rand = (n) => Math.floor(Math.random() * n);

// table = 0 means "mix of all tables"
function makeQuestion(table) {
  const a = table === 0 ? 1 + rand(12) : table;
  const b = 1 + rand(12);
  const answer = a * b;
  const options = new Set([answer]);
  while (options.size < 4) {
    const w = rand(2) ? a * (1 + rand(12)) : answer + (rand(5) - 2);
    if (w > 0) options.add(w);
  }
  return { a, b, answer, options: [...options].sort(() => Math.random() - 0.5) };
}

function Home({ onPick }) {
  return (
    <View style={s.wrap}>
      <Text style={s.title}>Jom belajar sifir!</Text>
      <Text style={s.sub}>Pilih sifir yang nak dilatih</Text>
      <View style={s.grid}>
        {Array.from({ length: 12 }, (_, i) => i + 1).map((n) => (
          <Pressable key={n} style={s.tile} onPress={() => onPick(n)}>
            <Text style={s.tileText}>{n}</Text>
          </Pressable>
        ))}
      </View>
      <Pressable style={s.wide} onPress={() => onPick(0)}>
        <Text style={s.wideText}>Campur semua sifir</Text>
      </Pressable>
    </View>
  );
}

function Quiz({ table, onExit, onRestart }) {
  const [qs] = useState(() => Array.from({ length: TOTAL }, () => makeQuestion(table)));
  const [i, setI] = useState(0);
  const [score, setScore] = useState(0);
  const [picked, setPicked] = useState(null);

  if (i >= TOTAL) {
    const stars = score >= 9 ? 3 : score >= 6 ? 2 : 1;
    return (
      <View style={s.wrap}>
        <Text style={s.title}>Tahniah!</Text>
        <Text style={s.stars}>{'⭐'.repeat(stars)}</Text>
        <Text style={s.sub}>Skor: {score} / {TOTAL}</Text>
        <Pressable style={s.wide} onPress={onRestart}>
          <Text style={s.wideText}>Main lagi</Text>
        </Pressable>
        <Pressable style={s.ghost} onPress={onExit}>
          <Text style={s.ghostText}>Pilih sifir lain</Text>
        </Pressable>
      </View>
    );
  }

  const q = qs[i];
  const choose = (opt) => {
    if (picked !== null) return;
    setPicked(opt);
    if (opt === q.answer) setScore(score + 1);
    setTimeout(() => {
      setI(i + 1);
      setPicked(null);
    }, 900);
  };

  const bg = (opt) => {
    if (picked === null) return C.card;
    if (opt === q.answer) return C.ok;
    return opt === picked ? C.bad : C.card;
  };

  return (
    <View style={s.wrap}>
      <Text style={s.sub}>Soalan {i + 1} / {TOTAL}</Text>
      <Text style={s.question}>{q.a} × {q.b} = ?</Text>
      <View style={s.options}>
        {q.options.map((opt) => (
          <Pressable key={opt} style={[s.option, { backgroundColor: bg(opt) }]} onPress={() => choose(opt)}>
            <Text style={s.optionText}>{opt}</Text>
          </Pressable>
        ))}
      </View>
      <Pressable style={s.ghost} onPress={onExit}>
        <Text style={s.ghostText}>Kembali</Text>
      </Pressable>
    </View>
  );
}

export default function App() {
  const [table, setTable] = useState(null);
  const [round, setRound] = useState(0);

  return (
    <SafeAreaView style={s.root}>
      <StatusBar barStyle="light-content" />
      {table === null ? (
        <Home onPick={setTable} />
      ) : (
        <Quiz key={round} table={table} onExit={() => setTable(null)} onRestart={() => setRound(round + 1)} />
      )}
    </SafeAreaView>
  );
}

const s = StyleSheet.create({
  root: { flex: 1, backgroundColor: C.bg },
  wrap: { flex: 1, padding: 20, justifyContent: 'center' },
  title: { color: C.sun, fontSize: 34, fontWeight: '800', textAlign: 'center' },
  sub: { color: C.text, fontSize: 18, textAlign: 'center', marginVertical: 12 },
  grid: { flexDirection: 'row', flexWrap: 'wrap', justifyContent: 'center', gap: 12, marginVertical: 12 },
  tile: { width: 80, height: 80, borderRadius: 20, backgroundColor: C.card, alignItems: 'center', justifyContent: 'center' },
  tileText: { color: C.sun, fontSize: 32, fontWeight: '800' },
  wide: { backgroundColor: C.sun, borderRadius: 20, paddingVertical: 18, marginTop: 12 },
  wideText: { color: C.bg, fontSize: 20, fontWeight: '800', textAlign: 'center' },
  ghost: { paddingVertical: 14, marginTop: 8 },
  ghostText: { color: C.text, fontSize: 16, textAlign: 'center', opacity: 0.8 },
  question: { color: C.text, fontSize: 56, fontWeight: '800', textAlign: 'center', marginVertical: 24 },
  options: { gap: 12 },
  option: { borderRadius: 20, paddingVertical: 20 },
  optionText: { color: C.text, fontSize: 30, fontWeight: '800', textAlign: 'center' },
  stars: { fontSize: 56, textAlign: 'center', marginVertical: 8 },
});
