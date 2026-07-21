import { useState, useEffect, useRef } from "react";

const styles = `
  @import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@300;400;500;600;700&display=swap');

  * { box-sizing: border-box; margin: 0; padding: 0; }

  .odov-root {
    background: #0a0a0a;
    color: #f5f5f5;
    font-family: 'Inter', sans-serif;
    height: 100vh;
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }

  /* COLLAR */
  .collar {
    width: 100%;
    height: 52px;
    background: repeating-linear-gradient(90deg, #111 0px, #111 18px, #e0e0e0 18px, #e0e0e0 36px);
    display: flex;
    align-items: center;
    padding: 0 16px;
    gap: 12px;
    flex-shrink: 0;
    box-shadow: 0 2px 20px rgba(0,0,0,0.7);
    position: relative;
  }
  .collar::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 3px;
    background: linear-gradient(90deg, #111, #fff, #111, #fff, #111);
  }
  .app-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 24px;
    letter-spacing: 3px;
    color: #111;
    background: #f0f0f0;
    padding: 1px 10px;
    border-radius: 3px;
  }
  .collar-right {
    margin-left: auto;
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .h-icon {
    width: 30px; height: 30px;
    border-radius: 50%;
    background: rgba(0,0,0,0.35);
    border: 1px solid rgba(0,0,0,0.3);
    display: flex; align-items: center; justify-content: center;
    cursor: pointer;
    font-size: 14px;
  }
  .avatar-chip {
    width: 32px; height: 32px;
    border-radius: 50%;
    background: #1a1a1a;
    color: #eee;
    font-size: 12px;
    font-weight: 600;
    display: flex; align-items: center; justify-content: center;
  }
  .status-dot {
    width: 8px; height: 8px;
    background: #4ade80;
    border-radius: 50%;
    box-shadow: 0 0 8px #4ade80;
    animation: pulse 2s infinite;
  }
  @keyframes pulse {
    0%,100% { opacity:1; transform:scale(1); }
    50% { opacity:0.5; transform:scale(1.3); }
  }

  /* MAIN */
  .main {
    flex: 1;
    display: flex;
    overflow: hidden;
  }

  /* VIDEO AREA */
  .video-area {
    flex: 1;
    position: relative;
    background: #050505;
    overflow: hidden;
  }
  .video-bg {
    width: 100%; height: 100%;
    background: radial-gradient(ellipse at 30% 40%, #1c1c1c 0%, #050505 70%);
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
  }
  .video-bg::before {
    content: '';
    position: absolute;
    inset: 0;
    background: repeating-linear-gradient(0deg, transparent, transparent 3px, rgba(255,255,255,0.012) 3px, rgba(255,255,255,0.012) 4px);
    pointer-events: none;
    z-index: 0;
  }
  .scan-line {
    position: absolute;
    left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, transparent, rgba(255,255,255,0.07), transparent);
    animation: scan 4s linear infinite;
    pointer-events: none;
    z-index: 1;
  }
  @keyframes scan {
    0% { top: -2px; }
    100% { top: 100%; }
  }

  /* SIGNAL */
  .signal-bars {
    position: absolute;
    top: 22px; left: 20px;
    display: flex; gap: 3px; align-items: flex-end;
    z-index: 2;
  }
  .bar { width: 5px; background: rgba(255,255,255,0.55); border-radius: 1px; }

  /* TIMER */
  .call-timer {
    position: absolute;
    top: 20px; right: 20px;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 19px; letter-spacing: 3px;
    color: rgba(255,255,255,0.4);
    background: rgba(0,0,0,0.45);
    padding: 3px 12px; border-radius: 20px;
    border: 1px solid rgba(255,255,255,0.1);
    z-index: 2;
  }

  /* CALLER INFO */
  .caller-info {
    position: absolute;
    top: 20px; left: 50%;
    transform: translateX(-50%);
    text-align: center;
    z-index: 2;
  }
  .caller-name { font-size: 20px; font-weight: 600; text-shadow: 0 2px 8px rgba(0,0,0,0.8); }
  .call-status {
    font-size: 12px; color: rgba(255,255,255,0.45);
    margin-top: 3px; letter-spacing: 1px;
    animation: blink 1.5s infinite;
  }
  @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.3} }

  /* PARTICIPANTS */
  .participants {
    position: absolute;
    top: 66px; left: 50%;
    transform: translateX(-50%);
    display: flex;
    z-index: 2;
  }
  .p-avatar {
    width: 30px; height: 30px;
    border-radius: 50%;
    border: 2px solid #0a0a0a;
    background: #2a2a2a;
    display: flex; align-items: center; justify-content: center;
    font-size: 14px;
    margin-left: -8px;
  }
  .p-count {
    font-size: 10px; color: rgba(255,255,255,0.35);
    position: absolute; top: 34px; left: 50%; transform: translateX(-50%);
    white-space: nowrap;
  }

  /* CALLER AVATAR */
  .caller-avatar {
    width: 150px; height: 150px;
    border-radius: 50%;
    background: repeating-conic-gradient(#222 0deg 10deg, #333 10deg 20deg);
    display: flex; align-items: center; justify-content: center;
    font-size: 68px;
    position: relative;
    box-shadow: 0 0 60px rgba(255,255,255,0.07);
    z-index: 2;
  }
  .caller-avatar::after {
    content: '';
    position: absolute;
    inset: -4px;
    border-radius: 50%;
    border: 3px solid transparent;
    background: conic-gradient(#fff, #555, #fff, #222, #fff) border-box;
    -webkit-mask: linear-gradient(#fff 0 0) padding-box, linear-gradient(#fff 0 0);
    -webkit-mask-composite: destination-out;
    mask-composite: exclude;
    animation: spin 8s linear infinite;
  }
  @keyframes spin { to { transform: rotate(360deg); } }

  /* PiP */
  .self-preview {
    position: absolute;
    bottom: 110px; right: 16px;
    width: 90px; height: 128px;
    border-radius: 12px;
    background: linear-gradient(135deg, #1a1a1a, #2a2a2a);
    border: 2px solid rgba(255,255,255,0.18);
    display: flex; align-items: center; justify-content: center;
    font-size: 34px;
    cursor: pointer;
    box-shadow: 0 8px 32px rgba(0,0,0,0.6);
    z-index: 3;
  }
  .muted-badge {
    position: absolute;
    bottom: 6px; left: 50%; transform: translateX(-50%);
    background: rgba(229,62,62,0.9);
    font-size: 9px; color: white;
    padding: 2px 6px; border-radius: 8px;
    white-space: nowrap;
  }

  /* REACT FLOAT */
  .react-float {
    position: absolute;
    bottom: 90px;
    font-size: 28px;
    pointer-events: none;
    z-index: 10;
    animation: floatUp 3s ease-out forwards;
  }
  @keyframes floatUp {
    0% { opacity:1; transform:translateY(0) scale(1); }
    100% { opacity:0; transform:translateY(-180px) scale(1.5); }
  }

  /* CONTROLS */
  .video-controls {
    position: absolute;
    bottom: 0; left: 0; right: 0;
    padding: 18px;
    background: linear-gradient(transparent, rgba(0,0,0,0.92));
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 14px;
    z-index: 4;
  }
  .ctrl-btn {
    border-radius: 50%;
    border: none; cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    font-size: 19px;
    transition: all 0.18s;
    width: 52px; height: 52px;
    position: relative;
  }
  .ctrl-btn:hover { transform: scale(1.1); }
  .ctrl-btn:active { transform: scale(0.93); }
  .ctrl-default { background: rgba(255,255,255,0.11); color: white; border: 1px solid rgba(255,255,255,0.18) !important; }
  .ctrl-default:hover { background: rgba(255,255,255,0.2) !important; }
  .ctrl-end { background: #e53e3e !important; color: white; width: 64px !important; height: 64px !important; font-size: 22px !important; box-shadow: 0 4px 20px rgba(229,62,62,0.5); }
  .ctrl-active { background: white !important; color: black !important; }

  .ctrl-tip {
    position: absolute;
    bottom: 110%;
    left: 50%; transform: translateX(-50%);
    background: rgba(0,0,0,0.8);
    color: white;
    font-size: 10px;
    padding: 3px 7px;
    border-radius: 5px;
    white-space: nowrap;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.15s;
  }
  .ctrl-btn:hover .ctrl-tip { opacity: 1; }

  /* STRIPE ACCENT */
  .stripe-accent {
    height: 5px;
    background: repeating-linear-gradient(90deg, #111 0px, #111 12px, #ddd 12px, #ddd 24px);
    flex-shrink: 0;
  }

  /* CHAT PANEL */
  .chat-panel {
    width: 280px;
    background: #0e0e0e;
    border-left: 1px solid rgba(255,255,255,0.07);
    display: flex;
    flex-direction: column;
    flex-shrink: 0;
  }
  .chat-header {
    padding: 14px 16px;
    border-bottom: 3px solid transparent;
    border-image: repeating-linear-gradient(90deg,#111 0px,#111 12px,#ccc 12px,#ccc 24px) 1;
    display: flex; align-items: center; gap: 8px;
    flex-shrink: 0;
  }
  .chat-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 17px; letter-spacing: 2px;
    color: rgba(255,255,255,0.88);
  }
  .msg-count {
    margin-left: auto;
    background: white; color: black;
    font-size: 10px; font-weight: 700;
    padding: 1px 7px; border-radius: 10px;
  }

  .messages {
    flex: 1;
    overflow-y: auto;
    padding: 14px;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .messages::-webkit-scrollbar { width: 2px; }
  .messages::-webkit-scrollbar-thumb { background: #333; border-radius: 2px; }

  .msg {
    max-width: 86%;
    padding: 9px 13px;
    font-size: 12.5px;
    line-height: 1.5;
    position: relative;
  }
  .msg-recv {
    background: rgba(255,255,255,0.07);
    border: 1px solid rgba(255,255,255,0.09);
    align-self: flex-start;
    border-radius: 4px 14px 14px 14px;
    color: #f0f0f0;
  }
  .msg-sent {
    background: rgba(255,255,255,0.9);
    color: #111;
    align-self: flex-end;
    border-radius: 14px 4px 14px 14px;
  }
  .msg-time { font-size: 9.5px; opacity: 0.4; margin-top: 3px; }

  .msg-input-area {
    padding: 10px 12px;
    border-top: 1px solid rgba(255,255,255,0.07);
    display: flex; gap: 8px; align-items: center;
    flex-shrink: 0;
  }
  .msg-input {
    flex: 1;
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.11);
    border-radius: 22px;
    color: white;
    font-family: 'Inter', sans-serif;
    font-size: 12.5px;
    padding: 9px 14px;
    outline: none;
    transition: border-color 0.18s;
  }
  .msg-input:focus { border-color: rgba(255,255,255,0.28); }
  .msg-input::placeholder { color: rgba(255,255,255,0.28); }
  .send-btn {
    width: 38px; height: 38px;
    border-radius: 50%;
    background: white;
    border: none; cursor: pointer;
    font-size: 16px;
    display: flex; align-items: center; justify-content: center;
    transition: all 0.18s;
  }
  .send-btn:hover { transform: scale(1.1); background: #eee; }

  /* BOTTOM STRIPE */
  .bottom-stripe {
    height: 7px;
    background: repeating-linear-gradient(90deg, #0a0a0a 0px, #0a0a0a 16px, #d0d0d0 16px, #d0d0d0 32px);
    flex-shrink: 0;
  }

  /* END SCREEN */
  .end-screen {
    height: 100vh;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    background: #0a0a0a;
    gap: 14px;
  }
  .end-screen button {
    margin-top: 16px;
    padding: 11px 28px;
    border-radius: 28px;
    background: white; color: #111;
    font-size: 14px; font-weight: 600;
    border: none; cursor: pointer;
    letter-spacing: 0.5px;
  }
`;

const REACTS = ["😂","❤️","👏","🔥","😍","🎉","👍"];
const getTime = () => new Date().toLocaleTimeString("en",{hour:"2-digit",minute:"2-digit"});

export default function OdovCall() {
  const [seconds, setSeconds] = useState(0);
  const [muted, setMuted] = useState(false);
  const [camOff, setCamOff] = useState(false);
  const [sharing, setSharing] = useState(false);
  const [ended, setEnded] = useState(false);
  const [msgs, setMsgs] = useState([
    { id:1, type:"recv", text:"Bhai screen share kar na, code dekhna hai 👀", time:"10:32 AM" },
    { id:2, type:"sent", text:"Haan abhi karta hoon, ek sec", time:"10:33 AM" },
    { id:3, type:"recv", text:"Okay okay, koi rush nahi 😄", time:"10:33 AM" },
  ]);
  const [input, setInput] = useState("");
  const [reaction, setReaction] = useState(null);
  const [reactKey, setReactKey] = useState(0);
  const msgEndRef = useRef(null);

  // Timer
  useEffect(() => {
    if (ended) return;
    const id = setInterval(() => setSeconds(s => s + 1), 1000);
    return () => clearInterval(id);
  }, [ended]);

  // Scroll to bottom on new msg
  useEffect(() => {
    msgEndRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [msgs]);

  const timerStr = `${String(Math.floor(seconds/60)).padStart(2,"0")}:${String(seconds%60).padStart(2,"0")}`;

  const sendMsg = () => {
    if (!input.trim()) return;
    setMsgs(m => [...m, { id: Date.now(), type:"sent", text: input.trim(), time: getTime() }]);
    setInput("");
  };

  const sendReact = () => {
    const r = REACTS[Math.floor(Math.random() * REACTS.length)];
    setReaction({ emoji: r, left: (20 + Math.random() * 55) + "%" });
    setReactKey(k => k + 1);
  };

  if (ended) {
    return (
      <>
        <style>{styles}</style>
        <div className="end-screen">
          <div style={{fontSize:64}}>📵</div>
          <div style={{fontFamily:"'Bebas Neue',sans-serif",fontSize:34,letterSpacing:4,color:"#f5f5f5"}}>CALL ENDED</div>
          <div style={{color:"rgba(255,255,255,0.4)",fontSize:13}}>OdovCall — Stay Connected</div>
          <button onClick={() => { setEnded(false); setSeconds(0); }}>NEW CALL</button>
        </div>
      </>
    );
  }

  return (
    <>
      <style>{styles}</style>
      <div className="odov-root">

        {/* COLLAR HEADER */}
        <div className="collar">
          <div className="app-logo">OdovCall</div>
          <div className="collar-right">
            <div className="h-icon">🔔</div>
            <div className="h-icon">⚙️</div>
            <div className="avatar-chip">AK</div>
            <div className="status-dot" />
          </div>
        </div>

        <div className="main">

          {/* VIDEO AREA */}
          <div className="video-area">
            <div className="video-bg">
              <div className="scan-line" />

              {/* Signal bars */}
              <div className="signal-bars">
                <div className="bar" style={{height:8}} />
                <div className="bar" style={{height:12}} />
                <div className="bar" style={{height:16}} />
                <div className="bar" style={{height:20,opacity:0.2}} />
              </div>

              {/* Timer */}
              <div className="call-timer">{timerStr}</div>

              {/* Caller info */}
              <div className="caller-info">
                <div className="caller-name">Rahul Sharma</div>
                <div className="call-status">● CONNECTED</div>
              </div>

              {/* Participants */}
              <div className="participants">
                {["👨","👩","🧑"].map((e,i) => (
                  <div className="p-avatar" key={i} style={{marginLeft: i===0 ? 0 : -8}}>{e}</div>
                ))}
                <div className="p-count">3 participants</div>
              </div>

              {/* Caller avatar */}
              <div className="caller-avatar">👨‍💻</div>

              {/* PiP */}
              <div className="self-preview">
                😊
                {muted && <div className="muted-badge">MUTED</div>}
              </div>

              {/* Floating reaction */}
              {reaction && (
                <div
                  key={reactKey}
                  className="react-float"
                  style={{left: reaction.left}}
                >
                  {reaction.emoji}
                </div>
              )}
            </div>

            {/* Controls */}
            <div className="video-controls">
              <button
                className={`ctrl-btn ${muted ? "ctrl-active" : "ctrl-default"}`}
                onClick={() => setMuted(m => !m)}
              >
                {muted ? "🔇" : "🎤"}
                <span className="ctrl-tip">Mute</span>
              </button>
              <button
                className={`ctrl-btn ${camOff ? "ctrl-active" : "ctrl-default"}`}
                onClick={() => setCamOff(c => !c)}
              >
                {camOff ? "🚫" : "📷"}
                <span className="ctrl-tip">Camera</span>
              </button>
              <button
                className="ctrl-btn ctrl-end"
                onClick={() => setEnded(true)}
              >
                📵
                <span className="ctrl-tip">End Call</span>
              </button>
              <button
                className={`ctrl-btn ${sharing ? "ctrl-active" : "ctrl-default"}`}
                onClick={() => setSharing(s => !s)}
              >
                {sharing ? "✅" : "🖥️"}
                <span className="ctrl-tip">Screen Share</span>
              </button>
              <button className="ctrl-btn ctrl-default" onClick={sendReact}>
                😊
                <span className="ctrl-tip">React</span>
              </button>
            </div>

            <div className="stripe-accent" />
          </div>

          {/* CHAT PANEL */}
          <div className="chat-panel">
            <div className="chat-header">
              <span>💬</span>
              <div className="chat-title">Messages</div>
              <div className="msg-count">{msgs.length}</div>
            </div>

            <div className="messages">
              {msgs.map(m => (
                <div key={m.id} className={`msg ${m.type === "sent" ? "msg-sent" : "msg-recv"}`}>
                  {m.text}
                  <div className="msg-time">{m.time}</div>
                </div>
              ))}
              <div ref={msgEndRef} />
            </div>

            <div className="msg-input-area">
              <input
                className="msg-input"
                value={input}
                placeholder="Type a message..."
                onChange={e => setInput(e.target.value)}
                onKeyDown={e => e.key === "Enter" && sendMsg()}
              />
              <button className="send-btn" onClick={sendMsg}>➤</button>
            </div>
          </div>
        </div>

        {/* BOTTOM STRIPE */}
        <div className="bottom-stripe" />
      </div>
    </>
  );
}
