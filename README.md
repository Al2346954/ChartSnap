# ChartSnap
Your trading, explained
import React, { useState, useEffect } from 'react';
import { Camera, TrendingUp, TrendingDown, CheckSquare, FileText, X, ChevronLeft, ChevronRight, Zap, BarChart3, AlertCircle, Check } from 'lucide-react';

// Enhanced ChartSnap with Capture/Execute/Pass structure
export default function ChartSnapEnhanced() {
  const [activeSection, setActiveSection] = useState('works');
  const [modalOpen, setModalOpen] = useState(false);
  const [currentModal, setCurrentModal] = useState(null);
  const [currentItemIndex, setCurrentItemIndex] = useState(0);
  const [showOnboarding, setShowOnboarding] = useState(false);
  const [toast, setToast] = useState(null);
  const [hasData, setHasData] = useState(true);
  const [proofFilter, setProofFilter] = useState('all');
  const [selectedLog, setSelectedLog] = useState(null);

  // Ensure body has dark background
  React.useEffect(() => {
    document.body.style.backgroundColor = '#070A10';
    document.documentElement.style.backgroundColor = '#070A10';
    return () => {
      document.body.style.backgroundColor = '';
      document.documentElement.style.backgroundColor = '';
    };
  }, []);

  // Toast system
  const showToast = (message, action = null) => {
    setToast({ message, action });
    setTimeout(() => setToast(null), 3000);
  };

  // Enhanced data with capture/execute/pass structure
  const sections = {
    works: {
      title: "What Works",
      subtitle: "Your repeatable edge — and where you're not taking it",
      badge: { text: "Edge Detected", color: "lime", icon: TrendingUp },
      bgShift: "lime",
      items: [
        {
          title: "Trend pullback",
          metrics: "120 captures • 67 executed (56%) • 53 passed",
          subMetrics: "You're passing on +12.2R",
          description: "",
          impact: { value: "", trend: "up", color: "lime" },
          details: {
            setup: "Trend pullback",
            totalCaptures: 120,
            executed: 67,
            passed: 53,
            executionRate: "56%",
            
            // When executed
            expectancy: "+0.34R per trade",
            pWin: "58.2%",
            wins: 39,
            losses: 28,
            avgWinR: "+0.58R",
            avgLossR: "-0.34R",
            
            // When passed
            passedWouldWin: 32,
            passedWouldLose: 21,
            passedWinRate: "60%",
            passedAvgR: "+0.38R",
            missedProfit: "+12.2R",
            
            confidence: { level: "High", current: 120, needed: 50 },
            rule: "Trade when 3 of 4 conditions are true: trend aligned, pullback shallow, volume expanding, retest holds"
          }
        },
        {
          title: "Breakout retest",
          metrics: "89 captures • 52 executed (58%) • 37 passed",
          subMetrics: "You're passing on +13.4R",
          description: "",
          impact: { value: "", trend: "neutral", color: "lime" },
          details: {
            setup: "Breakout retest",
            totalCaptures: 89,
            executed: 52,
            passed: 37,
            executionRate: "58%",
            
            // When executed
            expectancy: "+0.41R per trade",
            pWin: "71.4%",
            wins: 37,
            losses: 15,
            avgWinR: "+0.62R",
            avgLossR: "-0.38R",
            
            // When passed
            passedWouldWin: 28,
            passedWouldLose: 9,
            passedWinRate: "76%",
            passedAvgR: "+0.48R",
            missedProfit: "+13.4R",
            
            confidence: { level: "High", current: 89, needed: 50 },
            rule: "Only enter after retest holds above breakout level"
          }
        }
      ]
    },
    bleeds: {
      title: "What Bleeds",
      subtitle: "Where you're losing money — and how to stop it",
      badge: { text: "Leak Found", color: "red", icon: TrendingDown },
      bgShift: "red",
      items: [
        {
          title: "Failed breakouts",
          metrics: "-0.62R avg, 14% wins (58 trades)",
          description: "",
          impact: { value: "", trend: "down", color: "red" },
          details: {
            setup: "Failed breakout",
            expectancy: "-0.62R per trade",
            pWin: "14.3%",
            avgWin: "$180",
            avgLoss: "$290",
            samples: 58,
            confidence: { level: "High", current: 58, needed: 50 },
            rule: "Skip any breakout that closes back inside the previous range"
          }
        },
        {
          title: "Re-entry clusters",
          metrics: "-0.41R avg per trade (58 trades, 18 clusters)",
          description: "",
          impact: { value: "", trend: "down", color: "yellow" },
          details: {
            setup: "Re-entry pattern",
            expectancy: "-0.41R per trade",
            clusters: "18",
            avgTrades: "3.2 per cluster",
            totalLoss: "$820",
            samples: 58,
            confidence: { level: "High", current: 58, needed: 50 },
            rule: "One screenshot = one trade maximum. To re-enter, take a new screenshot."
          }
        }
      ]
    },
    rules: {
      title: "Rules",
      subtitle: "Setup-specific conditions backed by your data",
      badge: { text: "3 Setups", color: "blue", icon: CheckSquare },
      bgShift: "blue",
      checklists: [
        {
          setupType: "Pullback Trades",
          conditions: [
            "Trend aligned",
            "Pullback shallow (< 50% retrace)",
            "Volume expanding",
            "Retest holds key level"
          ],
          requirement: "Execute when 3+ conditions met",
          edge: "+0.34R per trade",
          winRate: "58% wins",
          sampleSize: "67 trades"
        },
        {
          setupType: "Breakout Trades",
          conditions: [
            "Volume surge (1.5x+ avg)",
            "Close holds outside range",
            "Previous resistance becomes support"
          ],
          requirement: "Execute when all 3 conditions met",
          edge: "+0.28R per trade",
          winRate: "64% wins",
          sampleSize: "52 trades"
        },
        {
          setupType: "Continuation Trades",
          conditions: [
            "HTF trend confirmed",
            "LTF consolidation tight",
            "Break of consolidation with volume"
          ],
          requirement: "Execute when all 3 conditions met",
          edge: "+0.19R per trade",
          winRate: "55% wins",
          sampleSize: "43 trades"
        }
      ]
    },
    proof: {
      title: "Proof",
      subtitle: "Complete capture log → broker execution history",
      badge: { text: "342 Logged", color: "lime", icon: FileText },
      bgShift: "lime",
      logs: [
        {
          id: 1,
          date: "Jan 15",
          time: "14:32:18",
          ticker: "BTC/USD",
          type: "executed",
          symbol: "✓",
          outcome: "-4.2%",
          color: "red",
          hasCapture: true,
          captureData: {
            timestamp: "14:32:18",
            price: "$43,240",
            candles: {
              open: "43,180",
              high: "43,290",
              low: "43,150",
              close: "43,240"
            },
            volume: "High (1.2x avg)",
            keyLevels: "Above VWAP, below resistance at $43,500",
            setup: ["Trend aligned", "Pullback shallow", "Volume expanding", "Retest failed"],
            executionTime: "14:32:45",
            executionPrice: "$43,235",
            exitTime: "14:58:12",
            exitPrice: "$43,055",
            actualResult: "-$180",
            slippage: "-$5",
            cluster: "Trade 1 of 3 from this capture"
          }
        },
        {
          id: 2,
          date: "Jan 15",
          time: "10:11:05",
          ticker: "ETH/USD",
          type: "executed",
          symbol: "✓",
          outcome: "+11.5%",
          color: "lime",
          hasCapture: true,
          captureData: {
            timestamp: "10:11:05",
            price: "$2,340",
            candles: {
              open: "2,320",
              high: "2,345",
              low: "2,318",
              close: "2,340"
            },
            volume: "Average (0.9x avg)",
            keyLevels: "Above VWAP at $2,310, support held at $2,315",
            setup: ["Trend aligned", "Break confirmed", "Retest held", "Volume steady"],
            executionTime: "10:11:33",
            executionPrice: "$2,342",
            exitTime: "11:05:48",
            exitPrice: "$2,612",
            actualResult: "+$270",
            slippage: "+$2",
            cluster: null
          }
        },
        {
          id: 3,
          date: "Jan 15",
          time: "08:05:42",
          ticker: "EUR/USD",
          type: "passed",
          symbol: "○",
          outcome: "+3.0%",
          color: "blue",
          hasCapture: true,
          captureData: {
            timestamp: "08:05:42",
            price: "1.0845",
            candles: {
              open: "1.0838",
              high: "1.0852",
              low: "1.0835",
              close: "1.0845"
            },
            volume: "Low (0.6x avg)",
            keyLevels: "At VWAP, resistance at 1.0860",
            setup: ["Trend misaligned", "Volume low", "Breakout unconfirmed"],
            wouldHitTime: "09:20:15",
            wouldHitPrice: "1.0878",
            projectedResult: "+$330",
            reasoning: "Breakout confirmed after volume increased"
          }
        },
        {
          id: 4,
          date: "Jan 15",
          time: "07:15:20",
          ticker: "SPY",
          type: "untracked",
          symbol: "⚠",
          outcome: "-2.8%",
          color: "red",
          hasCapture: false,
          captureData: null
        },
        {
          id: 5,
          date: "Jan 14",
          time: "15:45:33",
          ticker: "BTC/USD",
          type: "executed",
          symbol: "✓",
          outcome: "+9.7%",
          color: "lime",
          hasCapture: true,
          captureData: {
            timestamp: "15:45:33",
            price: "$43,580",
            candles: {
              open: "43,520",
              high: "43,605",
              low: "43,515",
              close: "43,580"
            },
            volume: "High (1.4x avg)",
            keyLevels: "Above VWAP at $43,400, momentum strong",
            setup: ["Trend aligned", "Expansion candle", "Break + retest", "Volume surge"],
            executionTime: "15:45:58",
            executionPrice: "$43,585",
            exitTime: "16:32:10",
            exitPrice: "$44,005",
            actualResult: "+$420",
            slippage: "+$5",
            cluster: null
          }
        },
        {
          id: 6,
          date: "Jan 14",
          time: "11:20:15",
          ticker: "SPY",
          type: "passed",
          symbol: "○",
          outcome: "+3.6%",
          color: "blue",
          hasCapture: true,
          captureData: {
            timestamp: "11:20:15",
            price: "$495.80",
            candles: {
              open: "495.60",
              high: "495.95",
              low: "495.55",
              close: "495.80"
            },
            volume: "Average (1.0x avg)",
            keyLevels: "Below resistance at $496.20",
            setup: ["Pullback pattern", "Volume neutral", "Consolidation"],
            wouldHitTime: "13:45:30",
            wouldHitPrice: "$497.60",
            projectedResult: "+$180",
            reasoning: "Consolidation broke higher"
          }
        },
        {
          id: 7,
          date: "Jan 14",
          time: "09:15:08",
          ticker: "TSLA",
          type: "executed",
          symbol: "✓",
          outcome: "-5.8%",
          color: "red",
          hasCapture: true,
          captureData: {
            timestamp: "09:15:08",
            price: "$242.50",
            candles: {
              open: "242.20",
              high: "242.70",
              low: "242.15",
              close: "242.50"
            },
            volume: "Low (0.7x avg)",
            keyLevels: "Near VWAP at $242.30",
            setup: ["Chop pattern", "Volume declining", "No clear bias"],
            executionTime: "09:15:35",
            executionPrice: "$242.48",
            exitTime: "09:42:20",
            exitPrice: "$242.08",
            actualResult: "-$140",
            slippage: "-$2",
            cluster: "Trade 1 of 2 from this capture"
          }
        }
      ]
    }
  };

  const currentSection = sections[activeSection];
  const currentItems = currentSection.items || [];

  const openModal = (itemIndex) => {
    setCurrentItemIndex(itemIndex);
    setCurrentModal(currentItems[itemIndex]);
    setModalOpen(true);
    setProofFilter('all');
    setSelectedLog(null);
  };

  const closeModal = () => {
    setModalOpen(false);
    setProofFilter('all');
    setSelectedLog(null);
  };

  const nextItem = () => {
    const nextIndex = (currentItemIndex + 1) % currentItems.length;
    setCurrentItemIndex(nextIndex);
    setCurrentModal(currentItems[nextIndex]);
    setProofFilter('all');
    setSelectedLog(null);
  };

  const prevItem = () => {
    const prevIndex = (currentItemIndex - 1 + currentItems.length) % currentItems.length;
    setCurrentItemIndex(prevIndex);
    setCurrentModal(currentItems[prevIndex]);
    setProofFilter('all');
    setSelectedLog(null);
  };

  // Confidence bar component
  const ConfidenceBar = ({ confidence }) => {
    const percentage = Math.min((confidence.current / confidence.needed) * 100, 100);
    const getColor = () => {
      if (confidence.level === 'High') return 'bg-[#D0FF00]';
      if (confidence.level === 'Medium') return 'bg-yellow-500';
      return 'bg-slate-600';
    };

    return (
      <div className="bg-slate-800/90 rounded-lg p-3">
        <div className="text-[9px] font-black uppercase tracking-widest text-slate-600 mb-2">
          Confidence: {confidence.level}
        </div>
        <div className="flex items-center gap-2 mb-1">
          <div className="flex-1 h-2 bg-slate-700/50 rounded-full overflow-hidden">
            <div 
              className={`h-full ${getColor()} transition-all duration-500`}
              style={{ width: `${percentage}%` }}
            />
          </div>
        </div>
        <div className="text-[10px] font-mono text-slate-500">
          {confidence.current} captures total (need {confidence.needed} for confidence)
        </div>
      </div>
    );
  };

  // Empty state component
  const EmptyState = () => (
    <div className="bg-gradient-to-b from-slate-800/90 to-slate-900/90 border-2 border-slate-700/80 rounded-3xl p-8 backdrop-blur-xl shadow-2xl text-center">
      <div className="w-16 h-16 mx-auto mb-4 rounded-2xl bg-slate-700/60 border-2 border-slate-600 flex items-center justify-center">
        <Camera className="w-8 h-8 text-slate-600" />
      </div>
      <h3 className="text-lg font-black text-slate-300 mb-2">No trades yet</h3>
      <p className="text-sm text-slate-500 leading-relaxed mb-6 max-w-xs mx-auto">
        Link your broker and take 10+ screenshots to start seeing your edge
      </p>
      <button 
        onClick={() => showToast('Opening broker connection...', 'Setup')}
        className="px-6 py-3 rounded-2xl bg-[#D0FF00] hover:bg-[#b8e600] text-[#070A10] text-xs font-black uppercase tracking-wide transition-all"
      >
        Connect Broker
      </button>
    </div>
  );

  return (
    <div className="min-h-screen bg-[#070A10] text-slate-100 font-sans" style={{ backgroundColor: '#070A10', minHeight: '100vh' }}>
      {/* Dynamic background based on section */}
      <div className="fixed inset-0 pointer-events-none">
        <div 
          className="absolute inset-0 transition-opacity duration-700"
          style={{
            background: `
              radial-gradient(900px 600px at 10% 0%, ${
                currentSection.bgShift === 'lime' ? 'rgba(208,255,0,0.14)' :
                currentSection.bgShift === 'red' ? 'rgba(239,68,68,0.12)' :
                currentSection.bgShift === 'blue' ? 'rgba(59,130,246,0.12)' :
                'rgba(208,255,0,0.14)'
              }, transparent 60%),
              radial-gradient(700px 500px at 90% 10%, rgba(59,130,246,0.10), transparent 55%),
              radial-gradient(800px 600px at 50% 120%, rgba(239,68,68,0.08), transparent 60%)
            `
          }}
        />
      </div>

      {/* Banner at top - visual loop */}
      <div className="sticky top-0 z-30 bg-gradient-to-r from-slate-800/95 to-slate-900/95 border-b-2 border-slate-700/80 backdrop-blur-xl shadow-xl">
        <div className="max-w-md mx-auto px-4 py-3">
          <div className="flex items-center justify-center gap-3 text-xs font-bold">
            <div className="flex items-center gap-1.5 text-[#D0FF00]">
              <Camera className="w-4 h-4" />
              <span>Capture</span>
            </div>
            <Zap className="w-3.5 h-3.5 text-slate-500" />
            <div className="flex items-center gap-1.5 text-blue-400">
              <BarChart3 className="w-4 h-4" />
              <span>Execute</span>
            </div>
            <Zap className="w-3.5 h-3.5 text-slate-500" />
            <div className="flex items-center gap-1.5 text-slate-300">
              <FileText className="w-4 h-4" />
              <span>Verify</span>
            </div>
          </div>
        </div>
      </div>

      <div className="relative max-w-md mx-auto px-4 py-6 pb-12">
        {/* Enhanced Header */}
        <header className="mb-6">
          <div className="flex items-center justify-between mb-6">
            <div className="flex items-center gap-3">
              {/* Better logo with camera metaphor */}
              <div className="w-11 h-11 rounded-2xl bg-gradient-to-br from-[#D0FF00] to-[#a8cc00] flex items-center justify-center shadow-lg shadow-[#D0FF00]/20">
                <Camera className="w-6 h-6 text-[#070A10]" strokeWidth={2.5} />
              </div>
              <div>
                <h1 className="text-xl font-black tracking-tight leading-none">ChartSnap</h1>
                <p className="text-[10px] font-bold uppercase tracking-widest text-slate-500">Edge Verification</p>
              </div>
            </div>
            <button 
              onClick={() => setShowOnboarding(true)}
              className="w-10 h-10 rounded-full border-2 border-slate-600 bg-slate-700/60 hover:bg-slate-700/80 flex items-center justify-center transition-all hover:border-[#D0FF00]/50"
              title="How it works"
            >
              <AlertCircle className="w-5 h-5" />
            </button>
          </div>

          {/* Clearer value prop */}
          <div className="mb-5">
            <h2 className="text-3xl font-black tracking-tight leading-[1.1] mb-2">
              Your trading, <span className="text-[#D0FF00]">explained</span>
            </h2>
            <p className="text-sm text-slate-400 leading-relaxed">
              Screenshot your chart when considering a trade. We match it to your broker executions to show what really works.
            </p>
          </div>

          {/* Status badge */}
          <div className="flex items-center gap-2">
            <div className={`inline-flex items-center gap-2 px-3 py-1.5 rounded-full text-xs font-black uppercase tracking-wide border ${
              currentSection.badge.color === 'lime' ? 'bg-[#D0FF00]/10 border-[#D0FF00]/30 text-[#D0FF00]' :
              currentSection.badge.color === 'red' ? 'bg-red-500/10 border-red-500/30 text-red-400' :
              'bg-blue-500/10 border-blue-500/30 text-blue-400'
            }`}>
              <currentSection.badge.icon className="w-3.5 h-3.5" />
              {currentSection.badge.text}
            </div>
            <div className="text-xs text-slate-500 font-mono">
              {hasData ? '342 trades verified' : 'Awaiting data'}
            </div>
          </div>
        </header>

        {/* Better tab labels */}
        <nav className="grid grid-cols-4 gap-2 mb-6">
          {[
            { key: 'works', label: 'Works', icon: TrendingUp },
            { key: 'bleeds', label: 'Bleeds', icon: TrendingDown },
            { key: 'rules', label: 'Rules', icon: CheckSquare },
            { key: 'proof', label: 'Proof', icon: FileText }
          ].map(tab => (
            <button
              key={tab.key}
              onClick={() => setActiveSection(tab.key)}
              className={`px-3 py-3 rounded-2xl text-[10px] font-black uppercase tracking-wide transition-all ${
                activeSection === tab.key
                  ? 'bg-[#D0FF00]/10 border-2 border-[#D0FF00] text-[#D0FF00] shadow-lg shadow-[#D0FF00]/10'
                  : 'border-2 border-slate-700 bg-slate-800/60 text-slate-400 hover:border-slate-600 hover:bg-slate-800/80'
              }`}
            >
              <tab.icon className="w-4 h-4 mx-auto mb-1" />
              {tab.label}
            </button>
          ))}
        </nav>

        {/* Main content - show empty state if no data */}
        {!hasData ? (
          <EmptyState />
        ) : activeSection === 'proof' ? (
          // Proof section - show logs directly
          <div className="bg-gradient-to-b from-slate-800/90 to-slate-900/90 border-2 border-slate-700/80 rounded-3xl p-5 backdrop-blur-xl shadow-2xl">
            <div className="flex items-start justify-between gap-3 mb-4">
              <div>
                <h3 className="text-xs font-black uppercase tracking-widest text-slate-500 mb-1">
                  {currentSection.title}
                </h3>
                <p className="text-base font-bold text-slate-300 leading-snug">
                  {currentSection.subtitle}
                </p>
              </div>
            </div>

            <div className="h-px bg-gradient-to-r from-transparent via-slate-600 to-transparent my-4" />

            {/* Logs list - directly visible */}
            <div className="space-y-1.5 max-h-96 overflow-y-auto mb-4">
              {currentSection.logs.map((log) => (
                <button
                  key={log.id}
                  onClick={() => setSelectedLog(log)}
                  className="w-full flex items-center justify-between gap-3 bg-slate-800/70 hover:bg-slate-800/90 border border-slate-700 hover:border-[#D0FF00]/50 rounded-lg p-3 transition-all text-left"
                >
                  <div className="flex items-center gap-3 min-w-0 flex-1">
                    <div className="flex-shrink-0 text-lg">
                      {log.symbol}
                    </div>
                    <div className="min-w-0 flex-1">
                      <div className="flex items-center gap-2 mb-0.5">
                        <div className="text-xs font-bold text-slate-200">{log.ticker}</div>
                        <div className="text-[10px] font-mono text-slate-500">{log.date}</div>
                        <div className="text-[10px] font-mono text-slate-500">{log.time}</div>
                      </div>
                      {!log.hasCapture && (
                        <div className="text-[10px] text-red-400 font-bold">No capture logged</div>
                      )}
                    </div>
                  </div>
                  <div className="flex items-center gap-2 flex-shrink-0">
                    {/* Color badge */}
                    <div className={`px-2 py-1 rounded-md text-[10px] font-black ${
                      log.color === 'lime' ? 'bg-[#D0FF00]/15 text-[#D0FF00]' :
                      log.color === 'red' ? 'bg-red-500/15 text-red-400' :
                      'bg-blue-500/15 text-blue-400'
                    }`}>
                      {log.type === 'executed' ? 'EXEC' : log.type === 'passed' ? 'PASS' : 'UNTRK'}
                    </div>
                    {/* Outcome */}
                    <div className={`text-sm font-mono font-black ${
                      log.color === 'lime' ? 'text-[#D0FF00]' :
                      log.color === 'red' ? 'text-red-400' :
                      'text-blue-400'
                    }`}>
                      {log.outcome}
                    </div>
                  </div>
                </button>
              ))}
            </div>

            <div className="h-px bg-gradient-to-r from-transparent via-slate-600 to-transparent my-4" />

            <div className="text-xs text-center text-slate-500 leading-relaxed">
              Logged details preserved · Screenshots removed to save space
            </div>
          </div>
        ) : activeSection === 'rules' ? (
          // Rules section - show checklists directly
          <div className="bg-gradient-to-b from-slate-800/90 to-slate-900/90 border-2 border-slate-700/80 rounded-3xl p-5 backdrop-blur-xl shadow-2xl">
            <div className="flex items-start justify-between gap-3 mb-4">
              <div>
                <h3 className="text-xs font-black uppercase tracking-widest text-slate-500 mb-1">
                  {currentSection.title}
                </h3>
                <p className="text-base font-bold text-slate-300 leading-snug">
                  {currentSection.subtitle}
                </p>
              </div>
            </div>

            <div className="h-px bg-gradient-to-r from-transparent via-slate-600 to-transparent my-4" />

            {/* Checklists - directly visible */}
            <div className="space-y-6 mb-4">
              {currentSection.checklists.map((checklist, idx) => (
                <div key={idx} className="bg-slate-900/60 border border-slate-700 rounded-2xl p-4">
                  <h4 className="text-sm font-black uppercase tracking-tight text-slate-200 mb-3">
                    {checklist.setupType}
                  </h4>
                  
                  {/* Checklist */}
                  <div className="space-y-2 mb-3">
                    {checklist.conditions.map((condition, condIdx) => (
                      <div key={condIdx} className="flex items-start gap-3 text-sm text-slate-300">
                        <div className="w-4 h-4 rounded border-2 border-slate-600 bg-slate-800/50 flex-shrink-0 mt-0.5"></div>
                        <span className="leading-relaxed">{condition}</span>
                      </div>
                    ))}
                  </div>

                  <div className="h-px bg-slate-700/30 my-3" />

                  {/* Requirement */}
                  <div className="text-xs font-bold text-[#D0FF00] mb-2">
                    {checklist.requirement}
                  </div>

                  {/* Edge stats */}
                  <div className="flex items-center gap-3 text-xs text-slate-400">
                    <div>
                      <span className="text-slate-500">Edge:</span> <span className="font-mono font-bold text-slate-300">{checklist.edge}</span>
                    </div>
                    <div>
                      <span className="text-slate-500">{checklist.winRate}</span>
                    </div>
                    <div>
                      <span className="text-slate-500">({checklist.sampleSize})</span>
                    </div>
                  </div>
                </div>
              ))}
            </div>

            <div className="h-px bg-gradient-to-r from-transparent via-slate-600 to-transparent my-4" />

            <div className="text-xs text-center text-slate-500 leading-relaxed">
              Checklists built from your winning trades
            </div>
          </div>
        ) : (
          // Other sections - show items with NEW capture/execute/pass structure
          <div className="bg-gradient-to-b from-slate-800/90 to-slate-900/90 border-2 border-slate-700/80 rounded-3xl p-5 backdrop-blur-xl shadow-2xl">
            <div className="flex items-start justify-between gap-3 mb-4">
              <div>
                <h3 className="text-xs font-black uppercase tracking-widest text-slate-500 mb-1">
                  {currentSection.title}
                </h3>
                <p className="text-base font-bold text-slate-300 leading-snug">
                  {currentSection.subtitle}
                </p>
              </div>
            </div>

            <div className="h-px bg-gradient-to-r from-transparent via-slate-600 to-transparent my-4" />

            {/* Items with NEW preview showing capture/execute/pass */}
            <div className="space-y-3">
              {currentSection.items.map((item, idx) => (
                <button
                  key={idx}
                  onClick={() => openModal(idx)}
                  className="w-full text-left bg-slate-800/70 hover:bg-slate-800/90 border border-slate-700 hover:border-[#D0FF00]/50 rounded-2xl p-4 transition-all hover:-translate-y-0.5 group"
                >
                  <div className="mb-3">
                    <h4 className="text-sm font-black text-slate-100 leading-tight mb-2">
                      {item.title}
                    </h4>
                    <div className="text-[11px] font-mono text-slate-400 leading-relaxed mb-1">
                      {item.metrics}
                    </div>
                    {item.subMetrics && (
                      <div className="text-[11px] font-bold text-yellow-400">
                        {item.subMetrics}
                      </div>
                    )}
                  </div>
                </button>
              ))}
            </div>

            <div className="h-px bg-gradient-to-r from-transparent via-slate-700 to-transparent my-4" />

            <p className="text-xs text-center text-slate-500 leading-relaxed">
              Screenshots mark consideration · Broker data verifies outcomes
            </p>
          </div>
        )}

        {/* Footer */}
        <p className="text-xs text-center text-slate-600 mt-6 leading-relaxed">
          <span className="text-[#D0FF00] font-bold">R</span> = Risk unit. +0.34R means you make $34 for every $100 risked.
        </p>
      </div>

      {/* Enhanced Modal with NEW capture/execute/pass structure */}
      {modalOpen && currentModal && activeSection !== 'proof' && (
        <div 
          className="fixed inset-0 bg-black/70 backdrop-blur-sm z-50 flex items-end justify-center p-3"
          onClick={closeModal}
        >
          <div 
            className="w-full max-w-md bg-slate-800 border-2 border-slate-700 rounded-3xl shadow-2xl flex flex-col max-h-[90vh]"
            onClick={e => e.stopPropagation()}
          >
            {/* Modal header with navigation */}
            <div className="flex-shrink-0 bg-slate-800 border-b-2 border-slate-700 p-3 flex items-center justify-between gap-3">
              {currentItems.length > 1 && (
                <button
                  onClick={prevItem}
                  className="w-9 h-9 rounded-full border-2 border-slate-600 bg-slate-700/70 hover:bg-slate-700/90 flex items-center justify-center transition-all hover:border-[#D0FF00]/50"
                  title="Previous"
                >
                  <ChevronLeft className="w-4 h-4" />
                </button>
              )}
              <h3 className="text-sm font-black flex-1 text-center">
                {currentModal.title}
              </h3>
              {currentItems.length > 1 && (
                <button
                  onClick={nextItem}
                  className="w-9 h-9 rounded-full border border-slate-700 bg-slate-800/60 hover:bg-slate-800 flex items-center justify-center transition-all hover:border-[#D0FF00]/50"
                  title="Next"
                >
                  <ChevronRight className="w-4 h-4" />
                </button>
              )}
              <button
                onClick={closeModal}
                className="w-9 h-9 rounded-full border-2 border-slate-600 bg-slate-700/70 hover:bg-slate-700/90 flex items-center justify-center transition-all hover:border-red-500/50"
              >
                <X className="w-4 h-4" />
              </button>
            </div>

            {/* Modal body with improved hierarchy and fewer boxes */}
            <div className="flex-1 overflow-y-auto p-4">
              {/* Breadcrumb */}
              <div className="text-[10px] font-bold uppercase tracking-widest text-slate-600 mb-4">
                {currentSection.title} › {currentModal.title}
              </div>

              {/* What Works - cleaner, no box */}
              {currentModal.details.totalCaptures && (
                <>
                  {/* Title */}
                  <h4 className="text-xl font-black text-slate-100 mb-4">
                    {currentModal.title.toUpperCase()}
                  </h4>
                  
                  {/* Key stats inline */}
                  <div className="flex items-baseline gap-2 mb-3 flex-wrap">
                    <div className="text-2xl font-mono font-black text-[#D0FF00]">
                      {currentModal.details.pWin}
                    </div>
                    <div className="text-sm text-slate-400">win rate</div>
                    <div className="text-slate-600">•</div>
                    <div className="text-2xl font-mono font-black text-[#D0FF00]">
                      {currentModal.details.expectancy}
                    </div>
                    <div className="text-sm text-slate-400">per trade</div>
                  </div>

                  {/* Plain explanation */}
                  <div className="space-y-3 text-sm text-slate-300 leading-relaxed mb-5">
                    <p>
                      For every $100 you risk, you make <span className="font-bold text-[#D0FF00]">${Math.abs(parseFloat(currentModal.details.expectancy) * 100).toFixed(0)}</span> profit on average.
                    </p>
                    
                    <p className="text-xs text-slate-400">
                      {currentModal.details.wins} wins ({currentModal.details.avgWinR} avg) · {currentModal.details.losses} losses ({currentModal.details.avgLossR} avg)
                    </p>
                  </div>

                  <div className="h-px bg-slate-700/30 mb-5" />

                  {/* Capture stats - inline, subtle */}
                  <div className="mb-5">
                    <p className="text-xs text-slate-400 leading-relaxed">
                      You captured this <span className="text-slate-300 font-bold">{currentModal.details.totalCaptures} times</span>, 
                      traded it <span className="text-slate-300 font-bold">{currentModal.details.executed} times</span> ({currentModal.details.executionRate}), 
                      and passed <span className="text-blue-400 font-bold">{currentModal.details.passed} times</span>.
                    </p>
                  </div>

                  {/* When You Passed - ONLY box, the key insight */}
                  <div className="bg-yellow-500/10 border-2 border-yellow-500/50 rounded-xl p-4 mb-5">
                    <div className="flex items-baseline justify-between mb-2">
                      <div className="text-[10px] font-black uppercase tracking-widest text-yellow-500">
                        When You Passed
                      </div>
                      <div className="text-2xl font-mono font-black text-yellow-400">
                        {currentModal.details.missedProfit}
                      </div>
                    </div>
                    
                    <p className="text-xs text-slate-300 leading-relaxed">
                      {currentModal.details.passedWouldWin} would have won, {currentModal.details.passedWouldLose} would have lost. You're passing on positive edge.
                    </p>
                  </div>

                  {/* Confidence - inline badge, not a box */}
                  <div className="flex items-center gap-2 mb-4">
                    <div className="inline-flex items-center gap-1.5 px-2 py-1 rounded-md bg-[#D0FF00]/10 border border-[#D0FF00]/30">
                      <span className="text-[10px] font-black uppercase tracking-wide text-[#D0FF00]">High Confidence</span>
                    </div>
                    <span className="text-xs text-slate-500">
                      {currentModal.details.totalCaptures} captures (need 50+)
                    </span>
                  </div>

                  {/* Rule - simpler presentation */}
                  {currentModal.details.rule && (
                    <div className="bg-slate-900/40 rounded-xl p-4 border-l-4 border-[#D0FF00]">
                      <div className="text-[10px] font-black uppercase tracking-widest text-slate-500 mb-2">
                        Trade Rule
                      </div>
                      <div className="text-sm font-bold text-slate-200 leading-relaxed">
                        {currentModal.details.rule}
                      </div>
                    </div>
                  )}
                </>
              )}

              {/* What Bleeds - cleaner, no box */}
              {!currentModal.details.totalCaptures && currentModal.details.expectancy && !currentModal.details.clusters && (
                <>
                  {/* Title */}
                  <h4 className="text-xl font-black text-slate-100 mb-4">
                    {currentModal.title.toUpperCase()}
                  </h4>
                  
                  {/* Key stats inline */}
                  <div className="flex items-baseline gap-2 mb-3 flex-wrap">
                    <div className="text-2xl font-mono font-black text-red-400">
                      {currentModal.details.pWin}
                    </div>
                    <div className="text-sm text-slate-400">win rate</div>
                    <div className="text-slate-600">•</div>
                    <div className="text-2xl font-mono font-black text-red-400">
                      {currentModal.details.expectancy}
                    </div>
                    <div className="text-sm text-slate-400">per trade</div>
                  </div>

                  {/* Plain explanation */}
                  <div className="space-y-3 text-sm text-slate-300 leading-relaxed mb-5">
                    <p>
                      <span className="font-bold text-red-400">This setup loses money.</span> For every $100 you risk, you lose <span className="font-bold text-red-400">${Math.abs(parseFloat(currentModal.details.expectancy) * 100).toFixed(0)}</span> on average.
                    </p>
                    
                    <p className="text-xs text-slate-400">
                      Wins: {currentModal.details.avgWin} avg · Losses: {currentModal.details.avgLoss} avg
                      <br />
                      Your losses are bigger than your wins
                    </p>
                  </div>

                  <div className="h-px bg-slate-700/30 mb-5" />

                  {/* Confidence - inline badge */}
                  <div className="flex items-center gap-2 mb-4">
                    <div className="inline-flex items-center gap-1.5 px-2 py-1 rounded-md bg-red-500/10 border border-red-500/30">
                      <span className="text-[10px] font-black uppercase tracking-wide text-red-400">High Confidence</span>
                    </div>
                    <span className="text-xs text-slate-500">
                      {currentModal.details.samples} trades (need 50+)
                    </span>
                  </div>

                  {/* Avoid Rule */}
                  {currentModal.details.rule && (
                    <div className="bg-slate-900/40 rounded-xl p-4 border-l-4 border-red-500">
                      <div className="text-[10px] font-black uppercase tracking-widest text-slate-500 mb-2">
                        Avoid Rule
                      </div>
                      <div className="text-sm font-bold text-slate-200 leading-relaxed">
                        {currentModal.details.rule}
                      </div>
                    </div>
                  )}
                </>
              )}

              {/* Re-entry Clusters - cleaner */}
              {currentModal.details.clusters && (
                <>
                  {/* Title */}
                  <h4 className="text-xl font-black text-slate-100 mb-4">
                    {currentModal.title.toUpperCase()}
                  </h4>
                  
                  {/* Key stats inline */}
                  <div className="flex items-baseline gap-2 mb-3 flex-wrap">
                    <div className="text-2xl font-mono font-black text-yellow-400">
                      {currentModal.details.clusters}
                    </div>
                    <div className="text-sm text-slate-400">clusters</div>
                    <div className="text-slate-600">•</div>
                    <div className="text-2xl font-mono font-black text-yellow-400">
                      {currentModal.details.avgTrades}
                    </div>
                    <div className="text-sm text-slate-400">trades per screenshot</div>
                  </div>

                  {/* Plain explanation */}
                  <div className="space-y-3 text-sm text-slate-300 leading-relaxed mb-5">
                    <p>
                      <span className="font-bold text-yellow-400">You're revenge trading.</span> You lose <span className="font-bold text-red-400">{currentModal.details.expectancy}</span> per trade. Total damage: <span className="text-red-400 font-bold">{currentModal.details.totalLoss}</span>.
                    </p>
                    
                    <p className="text-xs text-slate-400">
                      {currentModal.details.samples} trades across {currentModal.details.clusters} clusters. When you re-enter from the same screenshot, you're chasing.
                    </p>
                  </div>

                  <div className="h-px bg-slate-700/30 mb-5" />

                  {/* Confidence - inline badge */}
                  <div className="flex items-center gap-2 mb-4">
                    <div className="inline-flex items-center gap-1.5 px-2 py-1 rounded-md bg-yellow-500/10 border border-yellow-500/30">
                      <span className="text-[10px] font-black uppercase tracking-wide text-yellow-400">High Confidence</span>
                    </div>
                    <span className="text-xs text-slate-500">
                      {currentModal.details.samples} trades (need 50+)
                    </span>
                  </div>

                  {/* Avoid Rule */}
                  {currentModal.details.rule && (
                    <div className="bg-slate-900/40 rounded-xl p-4 border-l-4 border-yellow-500">
                      <div className="text-[10px] font-black uppercase tracking-widest text-slate-500 mb-2">
                        Avoid Rule
                      </div>
                      <div className="text-sm font-bold text-slate-200 leading-relaxed">
                        {currentModal.details.rule}
                      </div>
                    </div>
                  )}
                </>
              )}
            </div>
          </div>
        </div>
      )}

      {/* Log Detail Modal - unchanged */}
      {selectedLog && (
        <div 
          className="fixed inset-0 bg-black/70 backdrop-blur-sm z-50 flex items-end justify-center p-3"
          onClick={() => setSelectedLog(null)}
        >
          <div 
            className="w-full max-w-md bg-slate-800 border-2 border-slate-700 rounded-3xl shadow-2xl flex flex-col max-h-[90vh]"
            onClick={e => e.stopPropagation()}
          >
            {/* Header */}
            <div className="flex-shrink-0 bg-slate-800 border-b border-slate-700/50 p-4 flex items-center justify-between gap-3">
              <div className="flex-1">
                <div className="text-sm font-black text-slate-300 mb-0.5">
                  {selectedLog.ticker}
                </div>
                <div className="text-xs font-mono text-slate-500">
                  {selectedLog.date} • {selectedLog.time}
                </div>
              </div>
              <button
                onClick={() => setSelectedLog(null)}
                className="w-9 h-9 rounded-full border border-slate-600 bg-slate-700/50 hover:bg-slate-700/70 flex items-center justify-center transition-all"
              >
                <X className="w-4 h-4" />
              </button>
            </div>

            {/* Body */}
            <div className="flex-1 overflow-y-auto p-4">
              {!selectedLog.hasCapture ? (
                // Untracked trade
                <div className="text-center py-8">
                  <div className="text-4xl mb-3">⚠️</div>
                  <div className="text-sm font-bold text-red-400 mb-2">No Capture Logged</div>
                  <div className="text-xs text-slate-400 leading-relaxed mb-4">
                    This trade was executed without logging a capture. No market data or context available for analysis.
                  </div>
                  <div className="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-slate-900/60 border border-slate-700">
                    <span className="text-xs text-slate-500">Result:</span>
                    <span className={`text-sm font-mono font-black ${selectedLog.color === 'lime' ? 'text-[#D0FF00]' : 'text-red-400'}`}>
                      {selectedLog.outcome}
                    </span>
                  </div>
                </div>
              ) : (
                // Full logged details
                <>
                  {/* Big Outcome */}
                  <div className="flex items-center justify-between mb-6">
                    <div className={`text-xs font-black uppercase tracking-wide px-2.5 py-1 rounded-full ${
                      selectedLog.type === 'executed' ? 'bg-[#D0FF00]/10 text-[#D0FF00]' : 'bg-blue-500/10 text-blue-400'
                    }`}>
                      {selectedLog.type}
                    </div>
                    <div className={`text-2xl font-mono font-black ${
                      selectedLog.color === 'lime' ? 'text-[#D0FF00]' :
                      selectedLog.color === 'red' ? 'text-red-400' :
                      'text-blue-400'
                    }`}>
                      {selectedLog.outcome}
                    </div>
                  </div>

                  {/* Simple Chart Visual */}
                  <div className="mb-6 bg-slate-900/40 rounded-xl p-4">
                    <svg viewBox="0 0 280 120" className="w-full h-24">
                      {/* Grid lines */}
                      <line x1="0" y1="30" x2="280" y2="30" stroke="rgba(100,116,139,0.1)" strokeWidth="1"/>
                      <line x1="0" y1="60" x2="280" y2="60" stroke="rgba(100,116,139,0.15)" strokeWidth="1"/>
                      <line x1="0" y1="90" x2="280" y2="90" stroke="rgba(100,116,139,0.1)" strokeWidth="1"/>
                      
                      {/* VWAP line */}
                      <line x1="0" y1="65" x2="280" y2="62" stroke="rgba(59,130,246,0.3)" strokeWidth="1" strokeDasharray="2,2"/>
                      <text x="285" y="64" fill="rgba(148,163,184,0.5)" fontSize="8">VWAP</text>
                      
                      {/* Sample candlesticks */}
                      {[
                        { x: 30, open: 70, close: 55, high: 50, low: 75, bull: true },
                        { x: 70, open: 55, close: 48, high: 45, low: 58, bull: true },
                        { x: 110, open: 48, close: 60, high: 45, low: 65, bull: false },
                        { x: 150, open: 60, close: 52, high: 48, low: 62, bull: true }, // Capture candle
                        { x: 190, open: 52, close: 45, high: 42, low: 54, bull: true },
                        { x: 230, open: 45, close: 35, high: 32, low: 48, bull: true }
                      ].map((candle, i) => (
                        <g key={i}>
                          {/* Wick */}
                          <line 
                            x1={candle.x} 
                            y1={candle.high} 
                            x2={candle.x} 
                            y2={candle.low} 
                            stroke={candle.bull ? "rgba(16,185,129,0.4)" : "rgba(239,68,68,0.4)"} 
                            strokeWidth="1"
                          />
                          {/* Body */}
                          <rect 
                            x={candle.x - 8} 
                            y={Math.min(candle.open, candle.close)} 
                            width="16" 
                            height={Math.abs(candle.close - candle.open) || 2}
                            fill={candle.bull ? "rgba(16,185,129,0.6)" : "rgba(239,68,68,0.6)"}
                            rx="1"
                          />
                          {/* Capture marker */}
                          {i === 3 && (
                            <>
                              <circle cx={candle.x} cy={candle.close - 15} r="4" fill="#D0FF00"/>
                              <text x={candle.x} y={candle.close - 22} fill="#D0FF00" fontSize="8" textAnchor="middle">↑</text>
                            </>
                          )}
                          {/* Entry marker */}
                          {selectedLog.type === 'executed' && i === 3 && (
                            <line x1={candle.x + 20} y1={candle.close} x2={candle.x + 30} y2={candle.close} stroke="#D0FF00" strokeWidth="2" markerEnd="url(#arrowhead)"/>
                          )}
                          {/* Exit marker */}
                          {selectedLog.type === 'executed' && i === 5 && (
                            <circle cx={candle.x} cy={candle.close} r="3" fill={selectedLog.color === 'lime' ? '#D0FF00' : '#ef4444'} opacity="0.8"/>
                          )}
                        </g>
                      ))}
                      
                      {/* Arrow marker definition */}
                      <defs>
                        <marker id="arrowhead" markerWidth="10" markerHeight="10" refX="5" refY="3" orient="auto">
                          <polygon points="0 0, 5 3, 0 6" fill="#D0FF00" />
                        </marker>
                      </defs>
                    </svg>
                    
                    {/* Chart legend */}
                    <div className="flex items-center justify-center gap-4 mt-2 text-[9px] text-slate-500">
                      <div className="flex items-center gap-1">
                        <div className="w-2 h-2 rounded-full bg-[#D0FF00]"></div>
                        <span>Capture</span>
                      </div>
                      {selectedLog.type === 'executed' && (
                        <>
                          <div className="flex items-center gap-1">
                            <div className="w-2 h-2 rounded-full bg-[#D0FF00]"></div>
                            <span>Entry</span>
                          </div>
                          <div className="flex items-center gap-1">
                            <div className={`w-2 h-2 rounded-full ${selectedLog.color === 'lime' ? 'bg-[#D0FF00]' : 'bg-red-400'}`}></div>
                            <span>Exit</span>
                          </div>
                        </>
                      )}
                    </div>
                  </div>

                  {/* Key Details - Inline */}
                  <div className="space-y-3 mb-6">
                    <div className="flex items-center justify-between text-xs">
                      <span className="text-slate-500">Price at capture</span>
                      <span className="font-mono font-bold text-slate-300">{selectedLog.captureData.price}</span>
                    </div>
                    <div className="flex items-center justify-between text-xs">
                      <span className="text-slate-500">Volume</span>
                      <span className="font-mono text-slate-400">{selectedLog.captureData.volume}</span>
                    </div>
                    <div className="flex items-center justify-between text-xs">
                      <span className="text-slate-500">Key level</span>
                      <span className="text-slate-400 text-right text-[11px] leading-relaxed">{selectedLog.captureData.keyLevels}</span>
                    </div>
                  </div>

                  <div className="h-px bg-slate-700/30 my-4" />

                  {/* Setup Conditions - Simple bullets */}
                  <div className="mb-6">
                    <div className="text-[10px] font-bold uppercase tracking-wider text-slate-500 mb-2">Setup</div>
                    <div className="space-y-1.5">
                      {selectedLog.captureData.setup.map((condition, idx) => (
                        <div key={idx} className="flex items-start gap-2 text-xs text-slate-300">
                          <span className="text-slate-600 text-[10px]">•</span>
                          <span className="leading-relaxed">{condition}</span>
                        </div>
                      ))}
                    </div>
                  </div>

                  {/* Execution Details - Subtle */}
                  {selectedLog.type === 'executed' && (
                    <>
                      <div className="h-px bg-slate-700/30 my-4" />
                      <div className="space-y-2">
                        <div className="flex items-center justify-between text-xs">
                          <span className="text-slate-500">Entry</span>
                          <span className="font-mono text-slate-400">{selectedLog.captureData.executionTime} @ {selectedLog.captureData.executionPrice}</span>
                        </div>
                        <div className="flex items-center justify-between text-xs">
                          <span className="text-slate-500">Exit</span>
                          <span className="font-mono text-slate-400">{selectedLog.captureData.exitTime} @ {selectedLog.captureData.exitPrice}</span>
                        </div>
                        {selectedLog.captureData.slippage && (
                          <div className="flex items-center justify-between text-xs">
                            <span className="text-slate-500">Slippage</span>
                            <span className="font-mono text-slate-500">{selectedLog.captureData.slippage}</span>
                          </div>
                        )}
                      </div>

                      {selectedLog.captureData.cluster && (
                        <div className="mt-4 flex items-start gap-2 text-xs text-yellow-400 bg-yellow-500/5 rounded-lg p-3">
                          <span>⚠️</span>
                          <span className="leading-relaxed">{selectedLog.captureData.cluster}</span>
                        </div>
                      )}
                    </>
                  )}

                  {/* Projected Outcome - Subtle */}
                  {selectedLog.type === 'passed' && (
                    <>
                      <div className="h-px bg-slate-700/30 my-4" />
                      <div className="space-y-2">
                        <div className="text-[10px] font-bold uppercase tracking-wider text-slate-500 mb-2">Would Have</div>
                        <div className="flex items-center justify-between text-xs">
                          <span className="text-slate-500">Target hit at</span>
                          <span className="font-mono text-slate-400">{selectedLog.captureData.wouldHitTime}</span>
                        </div>
                        <div className="flex items-center justify-between text-xs">
                          <span className="text-slate-500">Price</span>
                          <span className="font-mono text-slate-400">{selectedLog.captureData.wouldHitPrice}</span>
                        </div>
                        <div className="mt-3 text-xs text-slate-400 leading-relaxed bg-slate-900/40 rounded-lg p-3">
                          <span className="text-slate-500 font-bold">Why: </span>
                          {selectedLog.captureData.reasoning}
                        </div>
                      </div>
                    </>
                  )}
                </>
              )}
            </div>
          </div>
        </div>
      )}

      {/* Onboarding modal */}
      {showOnboarding && (
        <div 
          className="fixed inset-0 bg-black/70 backdrop-blur-sm z-50 flex items-center justify-center p-4"
          onClick={() => setShowOnboarding(false)}
        >
          <div 
            className="w-full max-w-md bg-slate-800 border-2 border-slate-700 rounded-3xl shadow-2xl p-6"
            onClick={e => e.stopPropagation()}
          >
            <div className="flex items-center justify-between mb-6">
              <h3 className="text-lg font-black">How ChartSnap Works</h3>
              <button
                onClick={() => setShowOnboarding(false)}
                className="w-9 h-9 rounded-full border-2 border-slate-600 bg-slate-700/70 hover:bg-slate-700/90 flex items-center justify-center"
              >
                <X className="w-4 h-4" />
              </button>
            </div>

            <div className="space-y-4 mb-6">
              <div className="flex items-start gap-3">
                <div className="w-10 h-10 rounded-xl bg-[#D0FF00]/10 border border-[#D0FF00]/30 flex items-center justify-center flex-shrink-0">
                  <Camera className="w-5 h-5 text-[#D0FF00]" />
                </div>
                <div>
                  <div className="text-sm font-bold text-slate-200 mb-1">1. Capture consideration</div>
                  <div className="text-xs text-slate-400 leading-relaxed">Screenshot your chart when you're thinking about a trade</div>
                </div>
              </div>

              <div className="flex items-start gap-3">
                <div className="w-10 h-10 rounded-xl bg-blue-500/10 border border-blue-500/30 flex items-center justify-center flex-shrink-0">
                  <BarChart3 className="w-5 h-5 text-blue-400" />
                </div>
                <div>
                  <div className="text-sm font-bold text-slate-200 mb-1">2. Link to execution</div>
                  <div className="text-xs text-slate-400 leading-relaxed">We match it to your broker data automatically</div>
                </div>
              </div>

              <div className="flex items-start gap-3">
                <div className="w-10 h-10 rounded-xl bg-slate-700/30 border border-slate-700 flex items-center justify-center flex-shrink-0">
                  <FileText className="w-5 h-5 text-slate-300" />
                </div>
                <div>
                  <div className="text-sm font-bold text-slate-200 mb-1">3. Explain the outcome</div>
                  <div className="text-xs text-slate-400 leading-relaxed">See why trades worked or failed with receipts</div>
                </div>
              </div>

              <div className="flex items-start gap-3">
                <div className="w-10 h-10 rounded-xl bg-purple-500/10 border border-purple-500/30 flex items-center justify-center flex-shrink-0">
                  <CheckSquare className="w-5 h-5 text-purple-400" />
                </div>
                <div>
                  <div className="text-sm font-bold text-slate-200 mb-1">4. One rule for tomorrow</div>
                  <div className="text-xs text-slate-400 leading-relaxed">Follow the single behavioral change that improves your edge</div>
                </div>
              </div>
            </div>

            <button 
              onClick={() => setShowOnboarding(false)}
              className="w-full py-3 px-4 rounded-2xl bg-[#D0FF00] hover:bg-[#b8e600] text-[#070A10] text-xs font-black uppercase tracking-wide transition-all"
            >
              Got It
            </button>
          </div>
        </div>
      )}

      {/* Toast notification system */}
      {toast && (
        <div className="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 animate-in fade-in slide-in-from-bottom-2 duration-300">
          <div className="bg-slate-800 border-2 border-slate-700 rounded-2xl px-4 py-3 shadow-2xl flex items-center gap-3 backdrop-blur-xl">
            <Check className="w-4 h-4 text-[#D0FF00] flex-shrink-0" />
            <span className="text-sm font-bold text-slate-200">{toast.message}</span>
            {toast.action && (
              <button 
                onClick={() => {
                  setToast(null);
                  showToast(`Opening ${toast.action}...`);
                }}
                className="text-xs font-black uppercase tracking-wide text-[#D0FF00] hover:text-[#b8e600] transition-colors"
              >
                {toast.action}
              </button>
            )}
          </div>
        </div>
      )}
    </div>
  );
}
