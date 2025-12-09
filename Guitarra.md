import React, { useState, useRef, useEffect } from "react";

// Guitar Tab Player - single-file React component // - Paste a standard 6-line ASCII tablature in the textarea (e.g. lines starting with e| B| G| D| A| E|) // - Press Play to hear a simple synthesized plucked-string approximation // - Adjust tempo and note length // Styling uses Tailwind classes (works in projects with Tailwind configured)

export default function GuitarTabPlayer() { const [tabText, setTabText] = useState(sampleTab); const [tempo, setTempo] = useState(90); // BPM const [noteLength, setNoteLength] = useState(1); // fraction of beat (1 = quarter note) const [isPlaying, setIsPlaying] = useState(false); const [currentCol, setCurrentCol] = useState(-1); const audioCtxRef = useRef(null); const scheduledRef = useRef([]); const playStartRef = useRef(0); const rafRef = useRef(null); const parsedRef = useRef(null);

useEffect(() => { return () => { stop(); if (audioCtxRef.current) audioCtxRef.current.close?.(); cancelAnimationFrame(rafRef.current); }; // eslint-disable-next-line react-hooks/exhaustive-deps }, []);

function ensureAudio() { if (!audioCtxRef.current) { const Ctx = window.AudioContext || window.webkitAudioContext; audioCtxRef.current = new Ctx(); } return audioCtxRef.current; }

// Standard tuning base MIDI numbers for each string from top to bottom of tab (high e to low E) const stringBaseMidi = [64, 59, 55, 50, 45, 40];

function midiToFreq(m) { return 440 * Math.pow(2, (m - 69) / 12); }

// Play a plucked note using a short envelope and a bandpass filter to make it guitar-like function schedulePluck(time, freq, dur) { const ctx = ensureAudio(); const osc = ctx.createOscillator(); // Use triangle for a softer pluck osc.type = "triangle"; osc.frequency.setValueAtTime(freq, time);

const gain = ctx.createGain();
const filter = ctx.createBiquadFilter();
filter.type = "bandpass";
filter.frequency.setValueAtTime(freq, time);
filter.Q.setValueAtTime(6, time);

osc.connect(filter);
filter.connect(gain);
gain.connect(ctx.destination);

// quick pluck envelope
const attack = 0.002;
const release = Math.min(dur, 1);
gain.gain.setValueAtTime(0.0001, time);
gain.gain.exponentialRampToValueAtTime(1, time + attack);
gain.gain.exponentialRampToValueAtTime(0.0001, time + attack + release);

osc.start(time);
osc.stop(time + attack + release + 0.02);

// keep reference to nodes so we can cancel if needed
scheduledRef.current.push({ osc, gain, filter });

}

// Parse ASCII tab into events keyed by column index function parseTab(text) { const lines = text.split("\n").map((l) => l.replace(/\r/g, "")); // Find the six tab lines that start with e| or E| (high to low) // We'll look for a contiguous block of 6 lines that contain "|" and typical string names let block = null; for (let i = 0; i <= lines.length - 6; i++) { const slice = lines.slice(i, i + 6); const check = slice.every((ln) => /^(?:e|B|G|D|A|E)|/i.test(ln.trim())); if (check) { block = slice.map((ln) => ln.trim()); break; } } if (!block) { // fallback: try to take the last 6 non-empty lines const nonEmpty = lines.filter((l) => l.trim() !== ""); if (nonEmpty.length >= 6) block = nonEmpty.slice(-6); else block = Array(6).fill(""); }

// Remove the leading 'e|' or similar and keep the rest
const content = block.map((ln) => {
  const idx = ln.indexOf("|");
  return idx >= 0 ? ln.slice(idx + 1) : ln;
});

// Normalize line lengths by padding with -
const maxLen = Math.max(...content.map((c) => c.length));
const padded = content.map((c) => c.padEnd(maxLen, "-"));

// Iterate columns
const events = {}; // colIndex -> array of {stringIndex, fret}
for (let col = 0; col < maxLen; col++) {
  for (let s = 0; s < 6; s++) {
    const ch = padded[s][col];
    if (/[0-9]/.test(ch)) {
      // read full number (handle multi-digit frets)
      let num = ch;
      let nextCol = col + 1;
      while (nextCol < maxLen && /[0-9]/.test(padded[s][nextCol])) {
        num += padded[s][nextCol];
        // replace the consumed char with a placeholder so we don't double-read
        padded[s] = padded[s].slice(0, nextCol) + "-" + padded[s].slice(nextCol + 1);
        nextCol++;
      }
      const fret = parseInt(num, 10);
      if (!events[col]) events[col] = [];
      events[col].push({ stringIndex: s, fret });
    }
  }
}

return { events, columns: maxLen };

}

function play() { if (isPlaying) return; const ctx = ensureAudio(); const parsed = parseTab(tabText); parsedRef.current = parsed;

const secondsPerBeat = 60 / tempo;
const stepDur = secondsPerBeat / 1; // each column is a 'subdivision' of a beat; user can craft spacing
// Note: ASCII tabs are monospaced; spacing controls rhythmic feel.

// schedule all notes
const startTime = ctx.currentTime + 0.05; // small latency
playStartRef.current = startTime;
scheduledRef.current = [];

for (let col = 0; col < parsed.columns; col++) {
  const ev = parsed.events[col];
  if (!ev) continue;
  const when = startTime + col * stepDur * (1 / (noteLength || 1));
  for (const n of ev) {
    const baseMidi = stringBaseMidi[n.stringIndex];
    const midi = baseMidi + n.fret;
    const freq = midiToFreq(midi);
    schedulePluck(when, freq, secondsPerBeat * noteLength);
  }
}

// start visual playback tracking
setIsPlaying(true);
const startSys = performance.now();

function tick() {
  const elapsed = (audioCtxRef.current.currentTime - startTime) / (stepDur || 0.0001);
  const colIndex = Math.floor(elapsed);
  setCurrentCol((c) => (c !== colIndex ? colIndex : c));
  if (elapsed < parsed.columns + 1 && isPlaying) {
    rafRef.current = requestAnimationFrame(tick);
  } else {
    // finished
    setIsPlaying(false);
    setCurrentCol(-1);
  }
}
rafRef.current = requestAnimationFrame(tick);

}

function stop() { // clear scheduled nodes for (const node of scheduledRef.current) { try { node.osc.stop?.(); } catch (e) {} try { node.gain.disconnect(); node.filter.disconnect(); } catch (e) {} } scheduledRef.current = []; setIsPlaying(false); setCurrentCol(-1); cancelAnimationFrame(rafRef.current); }

// Simple render of tab with current column highlighted function renderTabPreview() { const parsed = parsedRef.current || parseTab(tabText); const lines = tabText.split("\n"); // We'll render the 6 main tab lines if available const block = (() => { const all = tabText.split("\n").map((l) => l.replace(/\r/g, "")); for (let i = 0; i <= all.length - 6; i++) { const slice = all.slice(i, i + 6); const check = slice.every((ln) => /^(?:e|B|G|D|A|E)|/i.test(ln.trim())); if (check) return slice.map((ln) => ln.trim()); } const nonEmpty = all.filter((l) => l.trim() !== ""); if (nonEmpty.length >= 6) return nonEmpty.slice(-6); return Array(6).fill("e|-".padEnd(3, "-")); })();

const content = block.map((ln) => {
  const idx = ln.indexOf("|");
  return idx >= 0 ? ln.slice(idx + 1) : ln;
});
const maxLen = Math.max(...content.map((c) => c.length));
const padded = content.map((c) => c.padEnd(maxLen, "-"));

return (
  <pre className="font-mono text-sm leading-4 overflow-auto max-h-56 p-2 bg-gray-50 rounded">
    {padded.map((line, si) => (
      <div key={si} className="whitespace-pre">
        <span className="font-bold mr-1">{["e","B","G","D","A","E"][si]}|</span>
        {Array.from(line).map((ch, i) => (
          <span
            key={i}
            className={
              "inline-block w-3 text-center " +
              (i === currentCol ? "bg-yellow-200 rounded" : "")
            }
          >
            {ch}
          </span>
        ))}
      </div>
    ))}
  </pre>
);

}

return ( <div className="p-4 max-w-4xl mx-auto"> <h1 className="text-2xl font-bold mb-3">Reproductor de Tablaturas de Guitarra</h1> <div className="grid grid-cols-1 md:grid-cols-2 gap-4"> <div> <label className="block font-medium mb-1">Pega tu tablatura (ASCII)</label> <textarea className="w-full h-64 p-2 border rounded font-mono text-sm" value={tabText} onChange={(e) => setTabText(e.target.value)} />

<div className="flex gap-2 mt-2 items-center">
        <button
          onClick={play}
          className="px-4 py-2 bg-green-600 text-white rounded disabled:opacity-50"
          disabled={isPlaying}
        >
          Play
        </button>
        <button onClick={stop} className="px-4 py-2 bg-red-600 text-white rounded">
          Stop
        </button>

        <label className="ml-2">Tempo (BPM)</label>
        <input
          type="number"
          value={tempo}
          onChange={(e) => setTempo(Math.max(30, Number(e.target.value) || 60))}
          className="w-20 p-1 border rounded"
        />

        <label className="ml-2">Long. nota (fracción de negra)</label>
        <input
          type="number"
          step="0.25"
          value={noteLength}
          onChange={(e) => setNoteLength(Math.max(0.125, Number(e.target.value) || 1))}
          className="w-20 p-1 border rounded"
        />
      </div>

      <div className="text-xs text-gray-600 mt-2">
        Consejos: usa tab en monoespacio, la separación por columnas define la división rítmica. Los
        números de dos dígitos (p.ej. 10) están soportados.
      </div>
    </div>

    <div>
      <label className="block font-medium mb-1">Previsualización</label>
      {renderTabPreview()}

      <div className="mt-3">
        <label className="block font-medium mb-1">Controles rápidos</label>
        <div className="grid grid-cols-2 gap-2">
          <button onClick={() => setTabText(sampleTab)} className="p-2 border rounded">Cargar ejemplo</button>
          <button onClick={() => { setTabText(""); }} className="p-2 border rounded">Limpiar</button>
        </div>
      </div>

      <div className="mt-3 text-sm text-gray-700">
        Nota técnica: este reproductor utiliza la Web Audio API para sintetizar notas. No es una emulación
        perfecta de guitarra, pero permite escuchar la melodía y el ritmo de una tablatura ASCII.
      </div>
    </div>
  </div>
</div>

); }

// ---- Sample tab to demonstrate functionality ---- const sampleTab = e|-----------------|\nB|-----------------|\nG|-----0-2-4-2-0---|\nD|-0-2-------------|\nA|-----------------|\nE|-----------------|;