# BOLOE AI - Complete Source Code

This file contains the complete source code for the BOLOE AI application, including the React components, styles, and system instructions.

## 1. App.tsx (Main Logic & UI)
```tsx
import React, { useState, useEffect, useRef } from 'react';
import { motion, AnimatePresence } from 'motion/react';
import { 
  Camera, 
  Upload, 
  Zap, 
  Lock, 
  ChevronRight, 
  Copy, 
  Check, 
  Image as ImageIcon,
  ArrowRight,
  LogOut,
  Sparkles,
  ExternalLink
} from 'lucide-react';
import { GoogleGenAI } from "@google/genai";
import { SYSTEM_INSTRUCTIONS } from './constants';

const ACCESS_CODE = "11.O6.3GPT"; // The required access code

export default function App() {
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const [checkingAuth, setCheckingAuth] = useState(true);

  useEffect(() => {
    const savedCode = localStorage.getItem('boloe_access_code');
    if (savedCode === ACCESS_CODE) {
      setIsAuthenticated(true);
    }
    setCheckingAuth(false);
  }, []);

  const handleLogin = (code: string) => {
    if (code === ACCESS_CODE) {
      localStorage.setItem('boloe_access_code', code);
      setIsAuthenticated(true);
      return true;
    }
    return false;
  };

  const handleLogout = () => {
    localStorage.removeItem('boloe_access_code');
    setIsAuthenticated(false);
  };

  if (checkingAuth) return null;

  return (
    <div className="min-h-screen bg-[#050505] text-white selection:bg-orange-500/30">
      <AnimatePresence mode="wait">
        {!isAuthenticated ? (
          <AuthGate onLogin={handleLogin} key="auth" />
        ) : (
          <MainApp onLogout={handleLogout} key="app" />
        )}
      </AnimatePresence>
    </div>
  );
}

function AuthGate({ onLogin }: { onLogin: (code: string) => boolean, key?: string }) {
  const [code, setCode] = useState('');
  const [error, setError] = useState(false);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (!onLogin(code)) {
      setError(true);
      setTimeout(() => setError(false), 500);
    }
  };

  return (
    <motion.div 
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}
      className="flex flex-col items-center justify-center min-h-screen px-6"
    >
      <div className="w-full max-w-sm space-y-8">
        <div className="text-center space-y-4">
          <motion.div
            initial={{ scale: 0.8, opacity: 0 }}
            animate={{ scale: 1, opacity: 1 }}
            transition={{ delay: 0.2 }}
            className="inline-flex items-center justify-center w-16 h-16 rounded-2xl bg-gradient-to-tr from-orange-600 to-orange-400 p-0.5"
          >
            <div className="w-full h-full rounded-[14px] bg-[#050505] flex items-center justify-center">
              <Zap className="w-8 h-8 text-orange-500 fill-orange-500/10" />
            </div>
          </motion.div>
          <h1 className="text-4xl font-bold tracking-tighter">BOLOE AI</h1>
          <p className="text-zinc-500 text-sm">Enter your access code to begin</p>
        </div>

        <form onSubmit={handleSubmit} className="space-y-4">
          <div className="relative">
            <input
              type="password"
              value={code}
              onChange={(e) => setCode(e.target.value)}
              placeholder="Access Code"
              className={`w-full bg-zinc-900/50 border ${error ? 'border-red-500 shadow-[0_0_15px_rgba(239,68,68,0.2)]' : 'border-zinc-800 focus:border-orange-500/50'} rounded-xl px-4 py-4 outline-none transition-all placeholder:text-zinc-700 text-center text-xl tracking-widest`}
            />
          </div>
          <button
            type="submit"
            className="w-full bg-white text-black font-semibold py-4 rounded-xl hover:bg-zinc-200 transition-colors flex items-center justify-center gap-2 group active:scale-[0.98]"
          >
            Authenticate
            <ChevronRight className="w-4 h-4 group-hover:translate-x-1 transition-transform" />
          </button>
        </form>

        <p className="text-center text-xs text-zinc-600 px-8">
          By authenticating, you agree to our terms of service for creator forensic analysis.
        </p>
      </div>
    </motion.div>
  );
}

function MainApp({ onLogout }: { onLogout: () => void, key?: string }) {
  const [image, setImage] = useState<string | null>(null);
  const [analyzing, setAnalyzing] = useState(false);
  const [result, setResult] = useState<string | null>(null);
  const [copied, setCopied] = useState(false);
  const fileInputRef = useRef<HTMLInputElement>(null);

  const handleImageUpload = (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (file) {
      const reader = new FileReader();
      reader.onloadend = () => {
        setImage(reader.result as string);
        setResult(null);
      };
      reader.readAsDataURL(file);
    }
  };

  const analyzeImage = async () => {
    if (!image) return;
    setAnalyzing(true);
    
    try {
      const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY as string });
      
      const base64Data = image.split(',')[1];
      const mimeType = image.split(';')[0].split(':')[1];

      const response = await ai.models.generateContent({
        model: "gemini-1.5-flash",
        contents: [
          {
            parts: [
              { inlineData: { data: base64Data, mimeType } },
              { text: "Analyze this image according to the Candid Realism Protocol v4.0 system instructions." }
            ]
          }
        ],
        generationConfig: {
          temperature: 0.7,
        }
      });

      setResult(response.response.text());
    } catch (error) {
      console.error("Analysis failed:", error);
      alert("Analysis failed. Please try again.");
    } finally {
      setAnalyzing(false);
    }
  };

  const copyToClipboard = () => {
    if (result) {
      navigator.clipboard.writeText(result);
      setCopied(true);
      setTimeout(() => setCopied(false), 2000);
    }
  };

  const redirectToGoogleFlow = () => {
    if (result) {
      const encodedPrompt = encodeURIComponent("Nano Banana 2: " + result);
      window.open(`https://www.google.com/search?q=${encodedPrompt}`, '_blank');
    }
  };

  return (
    <motion.div 
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      className="max-w-2xl mx-auto pb-32"
    >
      {/* Header */}
      <header className="sticky top-0 z-50 bg-[#050505]/80 backdrop-blur-xl border-b border-zinc-900 px-6 py-4 flex items-center justify-between">
        <div className="flex items-center gap-2">
          <div className="w-8 h-8 rounded-lg bg-orange-500 flex items-center justify-center">
            <Zap className="w-5 h-5 text-white fill-white/10 shadow-[0_0_10px_rgba(249,115,22,0.4)]" />
          </div>
          <span className="font-bold text-lg tracking-tight">BOLOE AI</span>
        </div>
        <button 
          onClick={onLogout}
          className="p-2 hover:bg-zinc-900 rounded-full transition-colors text-zinc-400"
        >
          <LogOut className="w-5 h-5" />
        </button>
      </header>

      <main className="px-6 pt-8 space-y-8">
        <div className="space-y-2">
          <h2 className="text-2xl font-semibold tracking-tight text-white/90">Forensic Lab</h2>
          <p className="text-zinc-500 text-sm">Upload a reference to reconstruct the moment.</p>
        </div>

        <div 
          onClick={() => fileInputRef.current?.click()}
          className={`relative group cursor-pointer aspect-square sm:aspect-video rounded-3xl border-2 border-dashed transition-all overflow-hidden flex flex-col items-center justify-center gap-4 ${image ? 'border-zinc-800' : 'border-zinc-800 hover:border-orange-500/50 hover:bg-zinc-900/40'}`}
        >
          <input 
            type="file" 
            ref={fileInputRef}
            onChange={handleImageUpload}
            accept="image/*"
            className="hidden"
          />
          
          {image ? (
            <>
              <img src={image} alt="Reference" className="absolute inset-0 w-full h-full object-cover" />
              <div className="absolute inset-0 bg-black/40 group-hover:opacity-100 opacity-0 transition-opacity flex items-center justify-center">
                <p className="text-sm font-medium bg-white/20 backdrop-blur-md px-4 py-2 rounded-full border border-white/30">Replace Image</p>
              </div>
            </>
          ) : (
            <div className="flex flex-col items-center gap-2">
              <div className="w-12 h-12 rounded-full bg-zinc-900 flex items-center justify-center group-hover:scale-110 transition-transform">
                <Camera className="w-6 h-6 text-zinc-400 group-hover:text-orange-500" />
              </div>
              <p className="text-zinc-400 text-sm font-medium">Tap to upload reference</p>
            </div>
          )}
        </div>

        {image && !result && (
          <motion.button
            initial={{ y: 20, opacity: 0 }}
            animate={{ y: 0, opacity: 1 }}
            onClick={analyzeImage}
            disabled={analyzing}
            className="w-full bg-orange-600 text-white font-bold py-5 rounded-2xl shadow-[0_10px_30px_rgba(234,88,12,0.2)] hover:bg-orange-500 transition-all active:scale-[0.98] flex items-center justify-center gap-3 disabled:opacity-50"
          >
            {analyzing ? (
              <>
                <div className="w-5 h-5 border-2 border-white/30 border-t-white rounded-full animate-spin" />
                Forensic Analysis...
              </>
            ) : (
              <>
                <Sparkles className="w-5 h-5" />
                Generate Protocol Prompt
              </>
            )}
          </motion.button>
        )}

        <AnimatePresence>
          {result && (
            <motion.div
              initial={{ height: 0, opacity: 0 }}
              animate={{ height: 'auto', opacity: 1 }}
              className="space-y-4"
            >
              <div className="flex items-center justify-between">
                <h3 className="text-zinc-400 text-[10px] font-bold uppercase tracking-widest px-1">Protocol Result</h3>
                <div className="flex gap-2">
                  <button 
                    onClick={copyToClipboard}
                    className="flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-zinc-900 text-[10px] font-bold uppercase tracking-wider hover:bg-zinc-800 transition-colors"
                  >
                    {copied ? <Check className="w-3 h-3 text-green-500" /> : <Copy className="w-3 h-3" />}
                    {copied ? 'Copied' : 'Copy Prompt'}
                  </button>
                </div>
              </div>

              <div className="relative group">
                <div className="absolute -inset-1 bg-gradient-to-r from-orange-600 to-amber-600 rounded-3xl blur opacity-20 group-hover:opacity-30 transition-opacity"></div>
                <div className="relative bg-[#0a0a0a] border border-zinc-900 rounded-2xl p-6 font-mono text-[13px] leading-relaxed text-zinc-400 max-h-[400px] overflow-y-auto custom-scrollbar">
                   {result.split('\n').map((line, i) => (
                    <p key={i} className="mb-4 last:mb-0">
                      {line === 'Use the input image as strict identity reference.' ? (
                        <span className="text-orange-500 font-bold">{line}</span>
                      ) : line}
                    </p>
                   ))}
                </div>
              </div>

              <div className="grid grid-cols-1 gap-3">
                <button 
                  onClick={redirectToGoogleFlow}
                  className="w-full bg-white text-black font-bold py-4 rounded-xl hover:bg-zinc-200 transition-all flex items-center justify-center gap-2 group"
                >
                  Nano Banana Redirect
                  <ExternalLink className="w-4 h-4 opacity-50 group-hover:opacity-100 transition-opacity" />
                </button>
                
                <button 
                  onClick={() => {
                    setImage(null);
                    setResult(null);
                  }}
                  className="w-full bg-zinc-900 border border-zinc-800 text-zinc-400 font-bold py-4 rounded-xl hover:text-white transition-all"
                >
                  New Analysis
                </button>
              </div>
            </motion.div>
          )}
        </AnimatePresence>
      </main>

      <nav className="fixed bottom-0 left-0 right-0 bg-[#050505]/95 backdrop-blur-xl border-t border-zinc-900 px-8 py-4 flex justify-around items-center z-50">
        <button className="p-2 text-white"><Zap className="w-6 h-6 fill-white" /></button>
        <button className="p-2 text-zinc-700 hover:text-zinc-500 transition-colors"><ImageIcon className="w-6 h-6" /></button>
        <div 
          onClick={() => fileInputRef.current?.click()}
          className="w-12 h-12 rounded-2xl bg-zinc-800 flex items-center justify-center border border-zinc-700 -mt-8 shadow-2xl cursor-pointer hover:bg-zinc-700 transition-colors"
        >
           <Upload className="w-6 h-6 text-white" />
        </div>
        <button className="p-2 text-zinc-700 hover:text-zinc-500 transition-colors"><Sparkles className="w-6 h-6" /></button>
        <div className="w-7 h-7 rounded-full bg-gradient-to-tr from-zinc-800 to-zinc-900 border border-zinc-700" />
      </nav>

      <style dangerouslySetInnerHTML={{ __html: \`
        .custom-scrollbar::-webkit-scrollbar {
          width: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
          background: transparent;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
          background: #18181b;
          border-radius: 10px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
          background: #27272a;
        }
      \`}} />
    </motion.div>
  );
}
```

## 2. index.css (Global Styles)
```css
@import "tailwindcss";

@theme {
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
}

body {
  background-color: #050505;
  color: white;
  font-family: var(--font-sans);
}
```

## 3. constants.ts (AI System Instructions)
*(The long Candid Realism Protocol instructions are stored here as `SYSTEM_INSTRUCTIONS` constant)*
