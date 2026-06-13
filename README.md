# Juned-import { useState, useEffect, useRef } from "react";

const COLORS = {
  bg: "#F0FBF4",
  card: "#FFFFFF",
  primary: "#2ECC71",
  primaryDark: "#27AE60",
  accent: "#FF6B6B",
  accentYellow: "#FFD93D",
  accentBlue: "#4ECDC4",
  text: "#2D3436",
  muted: "#636E72",
  light: "#DFE6E9",
};

const tabs = ["🏠 Home", "🥗 Diet", "💪 Exercise", "⏰ Alarms", "🤖 Coach"];

const getWeightCategory = (weight, height) => {
  const bmi = weight / ((height / 100) ** 2);
  if (bmi < 18.5) return { cat: "Underweight", bmi: bmi.toFixed(1) };
  if (bmi < 25) return { cat: "Normal", bmi: bmi.toFixed(1) };
  if (bmi < 30) return { cat: "Overweight", bmi: bmi.toFixed(1) };
  return { cat: "Obese", bmi: bmi.toFixed(1) };
};

const dietPlans = {
  Underweight: {
    goal: "Gain healthy weight 💪",
    calories: "2500-3000 kcal/day",
    meals: [
      { time: "8:00 AM", name: "Breakfast", items: ["Oats with banana & milk", "2 boiled eggs", "Handful of almonds"], emoji: "🍳" },
      { time: "11:00 AM", name: "Mid-Morning", items: ["Peanut butter toast", "A glass of whole milk"], emoji: "🥪" },
      { time: "1:00 PM", name: "Lunch", items: ["Brown rice", "Chicken/Dal", "Mixed veggies", "Curd"], emoji: "🍱" },
      { time: "4:00 PM", name: "Snack", items: ["Mixed nuts & seeds", "Fruit smoothie"], emoji: "🥤" },
      { time: "7:30 PM", name: "Dinner", items: ["Whole wheat roti", "Paneer/Fish curry", "Salad"], emoji: "🍛" },
    ],
    bestFoods: ["🥑 Avocado", "🥜 Peanut Butter", "🍌 Banana", "🧀 Cheese", "🥚 Eggs", "🐟 Salmon", "🌾 Oats", "🥛 Whole Milk"],
  },
  Normal: {
    goal: "Stay fit & energized ⚡",
    calories: "1800-2200 kcal/day",
    meals: [
      { time: "7:30 AM", name: "Breakfast", items: ["Greek yogurt with berries", "Whole grain toast", "Green tea"], emoji: "🫐" },
      { time: "10:30 AM", name: "Mid-Morning", items: ["Apple or orange", "A handful of walnuts"], emoji: "🍎" },
      { time: "1:00 PM", name: "Lunch", items: ["Quinoa or brown rice", "Grilled chicken/tofu", "Steamed veggies"], emoji: "🥗" },
      { time: "4:00 PM", name: "Snack", items: ["Hummus with veggies", "Herbal tea"], emoji: "🫙" },
      { time: "7:00 PM", name: "Dinner", items: ["Light soup", "Grilled fish/lentils", "Salad"], emoji: "🍲" },
    ],
    bestFoods: ["🫐 Berries", "🥦 Broccoli", "🍗 Chicken", "🥑 Avocado", "🌾 Quinoa", "🥚 Eggs", "🍵 Green Tea", "🥜 Almonds"],
  },
  Overweight: {
    goal: "Lose weight steadily 🔥",
    calories: "1400-1700 kcal/day",
    meals: [
      { time: "7:00 AM", name: "Breakfast", items: ["2 egg whites + 1 yolk scramble", "Cucumber & tomato salad", "Black coffee"], emoji: "🍳" },
      { time: "10:00 AM", name: "Mid-Morning", items: ["1 fruit (apple/pear)", "10 almonds"], emoji: "🍎" },
      { time: "12:30 PM", name: "Lunch", items: ["Small portion brown rice", "Dal/grilled chicken", "Large salad"], emoji: "🥗" },
      { time: "3:30 PM", name: "Snack", items: ["Buttermilk", "Celery sticks"], emoji: "🥬" },
      { time: "6:30 PM", name: "Dinner", items: ["Vegetable soup", "Steamed fish/tofu", "Stir-fried greens"], emoji: "🥣" },
    ],
    bestFoods: ["🥦 Broccoli", "🥬 Spinach", "🫐 Berries", "🍋 Lemon water", "🐟 Fish", "🫘 Lentils", "🥒 Cucumber", "🍵 Green Tea"],
  },
  Obese: {
    goal: "Transform your health 🌟",
    calories: "1200-1500 kcal/day",
    meals: [
      { time: "7:00 AM", name: "Breakfast", items: ["Warm lemon water first", "Vegetable omelette (2 eggs)", "1 slice whole grain toast"], emoji: "🍳" },
      { time: "10:00 AM", name: "Mid-Morning", items: ["1 small fruit", "Herbal tea (no sugar)"], emoji: "🍵" },
      { time: "12:00 PM", name: "Lunch", items: ["Large salad bowl", "Grilled chicken/lentils", "No rice/bread today"], emoji: "🥗" },
      { time: "3:00 PM", name: "Snack", items: ["Cucumber & carrot sticks", "Buttermilk"], emoji: "🥬" },
      { time: "6:00 PM", name: "Dinner", items: ["Clear vegetable soup", "Steamed fish or tofu", "Leafy greens"], emoji: "🍲" },
    ],
    bestFoods: ["🥬 Leafy Greens", "🫐 Berries", "🐟 Lean Fish", "🫘 Lentils", "🥒 Cucumber", "🍵 Green Tea", "🍋 Lemon", "🥦 Broccoli"],
  },
};

const exercisePlans = {
  Underweight: [
    { name: "Push-ups", sets: "3 x 10", emoji: "💪", desc: "Build upper body strength" },
    { name: "Squats", sets: "3 x 15", emoji: "🏋️", desc: "Strengthen legs & glutes" },
    { name: "Dumbbell Rows", sets: "3 x 12", emoji: "🔝", desc: "Build back muscles" },
    { name: "Plank", sets: "3 x 30 sec", emoji: "🧘", desc: "Core stability" },
    { name: "Walking", sets: "20 min", emoji: "🚶", desc: "Light cardio, no overburn" },
  ],
  Normal: [
    { name: "Jogging", sets: "30 min", emoji: "🏃", desc: "Maintain cardio fitness" },
    { name: "HIIT Circuit", sets: "3 x 10 min", emoji: "⚡", desc: "Full body burn" },
    { name: "Yoga", sets: "20 min", emoji: "🧘", desc: "Flexibility & balance" },
    { name: "Swimming", sets: "30 min", emoji: "🏊", desc: "Full body low impact" },
    { name: "Cycling", sets: "45 min", emoji: "🚴", desc: "Fun cardio option" },
  ],
  Overweight: [
    { name: "Brisk Walking", sets: "45 min", emoji: "🚶", desc: "Gentle calorie burn" },
    { name: "Water Aerobics", sets: "30 min", emoji: "💧", desc: "Easy on joints" },
    { name: "Chair Squats", sets: "3 x 12", emoji: "🪑", desc: "Leg strength starter" },
    { name: "Cycling", sets: "30 min", emoji: "🚴", desc: "Low impact cardio" },
    { name: "Stretching", sets: "15 min", emoji: "🤸", desc: "Improve flexibility" },
  ],
  Obese: [
    { name: "Daily Walking", sets: "30-45 min", emoji: "🚶", desc: "Start your journey here" },
    { name: "Seated Exercises", sets: "3 x 10", emoji: "🪑", desc: "Safe & joint-friendly" },
    { name: "Water Walking", sets: "20 min", emoji: "🌊", desc: "Zero joint stress" },
    { name: "Deep Breathing", sets: "10 min", emoji: "🧘", desc: "Stress & weight link" },
    { name: "Gentle Yoga", sets: "20 min", emoji: "🌸", desc: "Mobility & mindset" },
  ],
};

const motivationalQuotes = [
  "Every workout is a step toward the best version of you! 🌟",
  "You didn't come this far to only come this far! 💪",
  "Your body hears everything your mind says — stay positive! 🧠",
  "Small progress is still progress. Keep going, superstar! ⭐",
  "The only bad workout is the one you didn't do! 🔥",
  "You are stronger than you think. Prove it today! 💥",
  "Your future self is cheering you on right now! 🎉",
  "Sweat today, smile tomorrow! 😄",
];

export default function FitnessApp() {
  const [activeTab, setActiveTab] = useState(0);
  const [profile, setProfile] = useState({ name: "", weight: "", height: "", age: "" });
  const [profileSet, setProfileSet] = useState(false);
  const [alarms, setAlarms] = useState([]);
  const [newAlarm, setNewAlarm] = useState({ label: "", time: "", type: "food" });
  const [quote, setQuote] = useState(motivationalQuotes[0]);
  const [chatMessages, setChatMessages] = useState([
    { role: "assistant", text: "Hey there! 👋 I'm FitBuddy, your personal fitness friend! Set up your profile on the Home tab and I'll be here to help, motivate, and guide you every step of the way! 💪🌟" }
  ]);
  const [chatInput, setChatInput] = useState("");
  const [chatLoading, setChatLoading] = useState(false);
  const chatEndRef = useRef(null);

  useEffect(() => {
    const interval = setInterval(() => {
      setQuote(motivationalQuotes[Math.floor(Math.random() * motivationalQuotes.length)]);
    }, 8000);
    return () => clearInterval(interval);
  }, []);

  useEffect(() => {
    chatEndRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [chatMessages]);

  const weightInfo = profileSet ? getWeightCategory(Number(profile.weight), Number(profile.height)) : null;
  const diet = weightInfo ? dietPlans[weightInfo.cat] : null;
  const exercises = weightInfo ? exercisePlans[weightInfo.cat] : null;

  const handleSendChat = async () => {
    if (!chatInput.trim()) return;
    const userMsg = chatInput.trim();
    setChatInput("");
    setChatMessages(prev => [...prev, { role: "user", text: userMsg }]);
    setChatLoading(true);

    try {
      const systemPrompt = `You are FitBuddy, a fun, warm, and encouraging fitness companion app. You talk like a supportive best friend who happens to know a lot about fitness, nutrition, and healthy living. Keep responses short (2-4 sentences), upbeat, and practical. Use emojis naturally. ${profileSet ? `The user's name is ${profile.name}, they weigh ${profile.weight}kg, are ${profile.height}cm tall, and their BMI category is ${weightInfo?.cat}.` : "The user hasn't set up their profile yet."}`;

      const response = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-6",
          max_tokens: 1000,
          system: systemPrompt,
          messages: [
            ...chatMessages.filter(m => m.role !== "assistant" || chatMessages.indexOf(m) > 0).map(m => ({
              role: m.role,
              content: m.text
            })),
            { role: "user", content: userMsg }
          ]
        })
      });
      const data = await response.json();
      const reply = data.content?.[0]?.text || "I'm here for you! 💪 Keep going!";
      setChatMessages(prev => [...prev, { role: "assistant", text: reply }]);
    } catch {
      setChatMessages(prev => [...prev, { role: "assistant", text: "Oops, had a little hiccup! But I believe in you! 💪 Try again!" }]);
    }
    setChatLoading(false);
  };

  const addAlarm = () => {
    if (!newAlarm.label || !newAlarm.time) return;
    setAlarms(prev => [...prev, { ...newAlarm, id: Date.now() }]);
    setNewAlarm({ label: "", time: "", type: "food" });
  };

  const styles = {
    app: { fontFamily: "'Segoe UI', system-ui, sans-serif", background: COLORS.bg, minHeight: "100vh", maxWidth: 420, margin: "0 auto", position: "relative", paddingBottom: 80 },
    header: { background: `linear-gradient(135deg, ${COLORS.primary}, ${COLORS.accentBlue})`, padding: "20px 20px 16px", color: "#fff" },
    headerTitle: { fontSize: 22, fontWeight: 800, margin: 0 },
    headerSub: { fontSize: 13, opacity: 0.9, marginTop: 2 },
    quoteBar: { background: COLORS.accentYellow, padding: "10px 16px", fontSize: 13, fontWeight: 600, color: COLORS.text, textAlign: "center" },
    tabBar: { position: "fixed", bottom: 0, left: "50%", transform: "translateX(-50%)", width: "100%", maxWidth: 420, background: "#fff", borderTop: `2px solid ${COLORS.light}`, display: "flex", zIndex: 100 },
    tab: (active) => ({ flex: 1, padding: "10px 4px 8px", border: "none", background: active ? COLORS.bg : "#fff", color: active ? COLORS.primary : COLORS.muted, fontSize: 11, fontWeight: active ? 700 : 400, cursor: "pointer", borderTop: active ? `3px solid ${COLORS.primary}` : "3px solid transparent" }),
    content: { padding: 16 },
    card: { background: COLORS.card, borderRadius: 16, padding: 16, marginBottom: 14, boxShadow: "0 2px 12px rgba(0,0,0,0.07)" },
    label: { fontSize: 12, color: COLORS.muted, marginBottom: 4, fontWeight: 600, textTransform: "uppercase", letterSpacing: 0.5 },
    input: { width: "100%", padding: "10px 12px", borderRadius: 10, border: `1.5px solid ${COLORS.light}`, fontSize: 15, outline: "none", boxSizing: "border-box", marginBottom: 10 },
    btn: (color = COLORS.primary) => ({ background: color, color: "#fff", border: "none", borderRadius: 12, padding: "12px 20px", fontWeight: 700, fontSize: 15, cursor: "pointer", width: "100%" }),
    badge: (color) => ({ background: color + "22", color: color, borderRadius: 20, padding: "4px 10px", fontSize: 12, fontWeight: 700, display: "inline-block" }),
    mealCard: { borderLeft: `4px solid ${COLORS.primary}`, paddingLeft: 12, marginBottom: 12 },
    exCard: { display: "flex", alignItems: "center", gap: 12, padding: "12px 0", borderBottom: `1px solid ${COLORS.light}` },
    chatBubble: (isUser) => ({ background: isUser ? COLORS.primary : COLORS.light, color: isUser ? "#fff" : COLORS.text, borderRadius: isUser ? "18px 18px 4px 18px" : "18px 18px 18px 4px", padding: "10px 14px", maxWidth: "80%", fontSize: 14, lineHeight: 1.5, alignSelf: isUser ? "flex-end" : "flex-start" }),
    sectionTitle: { fontSize: 18, fontWeight: 800, color: COLORS.text, marginBottom: 12 },
  };

  return (
    <div style={styles.app}>
      {/* Header */}
      <div style={styles.header}>
        <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between" }}>
          <div>
            <p style={styles.headerTitle}>🏃 FitBuddy</p>
            <p style={styles.headerSub}>{profileSet ? `Hey ${profile.name}! Ready to crush it? 💪` : "Your fun fitness friend!"}</p>
          </div>
          {weightInfo && (
            <div style={{ textAlign: "right" }}>
              <div style={{ fontSize: 22, fontWeight: 900 }}>BMI {weightInfo.bmi}</div>
              <div style={{ fontSize: 11, opacity: 0.9 }}>{weightInfo.cat}</div>
            </div>
          )}
        </div>
      </div>

      {/* Quote Bar */}
      <div style={styles.quoteBar}>✨ {quote}</div>

      {/* Content */}
      <div style={styles.content}>

        {/* HOME TAB */}
        {activeTab === 0 && (
          <div>
            <p style={styles.sectionTitle}>Your Profile 👤</p>
            <div style={styles.card}>
              <div style={styles.label}>Your Name</div>
              <input style={styles.input} placeholder="What's your name?" value={profile.name} onChange={e => setProfile(p => ({ ...p, name: e.target.value }))} />
              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 10 }}>
                <div>
                  <div style={styles.label}>Weight (kg)</div>
                  <input style={styles.input} type="number" placeholder="e.g. 70" value={profile.weight} onChange={e => setProfile(p => ({ ...p, weight: e.target.value }))} />
                </div>
                <div>
                  <div style={styles.label}>Height (cm)</div>
                  <input style={styles.input} type="number" placeholder="e.g. 170" value={profile.height} onChange={e => setProfile(p => ({ ...p, height: e.target.value }))} />
                </div>
              </div>
              <div style={styles.label}>Age</div>
              <input style={styles.input} type="number" placeholder="e.g. 25" value={profile.age} onChange={e => setProfile(p => ({ ...p, age: e.target.value }))} />
              <button style={styles.btn()} onClick={() => { if (profile.name && profile.weight && profile.height) setProfileSet(true); }}>
                🚀 Get My Plan!
              </button>
            </div>

            {profileSet && weightInfo && diet && (
              <>
                <div style={{ ...styles.card, background: `linear-gradient(135deg, ${COLORS.primary}22, ${COLORS.accentBlue}22)`, border: `2px solid ${COLORS.primary}` }}>
                  <div style={{ fontSize: 28, textAlign: "center" }}>🎯</div>
                  <div style={{ textAlign: "center", fontWeight: 800, fontSize: 18, marginTop: 4 }}>Your Goal: {diet.goal}</div>
                  <div style={{ textAlign: "center", color: COLORS.muted, marginTop: 4 }}>{diet.calories}</div>
                  <div style={{ display: "flex", justifyContent: "center", gap: 8, marginTop: 10 }}>
                    <span style={styles.badge(COLORS.primary)}>BMI: {weightInfo.bmi}</span>
                    <span style={styles.badge(COLORS.accent)}>{weightInfo.cat}</span>
                  </div>
                </div>

                <div style={styles.card}>
                  <div style={styles.sectionTitle}>Today's Tip 💡</div>
                  <div style={{ fontSize: 14, color: COLORS.muted, lineHeight: 1.6 }}>
                    {weightInfo.cat === "Underweight" && "Focus on calorie-dense foods and strength training. Eat every 2-3 hours to fuel muscle growth. Rest is as important as exercise! 🌙"}
                    {weightInfo.cat === "Normal" && "You're doing amazing! Focus on variety in workouts and food. Try to stay active daily — even a 20-min walk counts! Keep that balance! ⚖️"}
                    {weightInfo.cat === "Overweight" && "Small changes = big results! Start with walking 30 mins daily and cutting sugary drinks. You've totally got this! 🌟"}
                    {weightInfo.cat === "Obese" && "Begin with gentle movement and focus on whole foods. Every single step counts. Be patient and kind with yourself — this is a journey! 💚"}
                  </div>
                </div>
              </>
            )}
          </div>
        )}

        {/* DIET TAB */}
        {activeTab === 1 && (
          <div>
            <p style={styles.sectionTitle}>Your Diet Plan 🥗</p>
            {!profileSet ? (
              <div style={{ ...styles.card, textAlign: "center", padding: 30 }}>
                <div style={{ fontSize: 40 }}>🥗</div>
                <div style={{ fontWeight: 700, marginTop: 8 }}>Set up your profile first!</div>
                <div style={{ color: COLORS.muted, fontSize: 13, marginTop: 4 }}>Go to 🏠 Home tab to enter your details</div>
              </div>
            ) : (
              <>
                <div style={{ ...styles.card, background: COLORS.primary + "15", border: `1.5px solid ${COLORS.primary}` }}>
                  <div style={{ fontWeight: 700 }}>🎯 Goal: {diet.goal}</div>
                  <div style={{ color: COLORS.muted, fontSize: 13, marginTop: 4 }}>📊 {diet.calories}</div>
                </div>

                <div style={styles.card}>
                  <div style={styles.sectionTitle}>Daily Meals 🍽️</div>
                  {diet.meals.map((meal, i) => (
                    <div key={i} style={styles.mealCard}>
                      <div style={{ display: "flex", alignItems: "center", gap: 6, marginBottom: 4 }}>
                        <span style={{ fontSize: 20 }}>{meal.emoji}</span>
                        <div>
                          <span style={{ fontWeight: 700, fontSize: 14 }}>{meal.name}</span>
                          <span style={{ color: COLORS.muted, fontSize: 12, marginLeft: 6 }}>{meal.time}</span>
                        </div>
                      </div>
                      {meal.items.map((item, j) => (
                        <div key={j} style={{ fontSize: 13, color: COLORS.muted, paddingLeft: 4 }}>• {item}</div>
                      ))}
                    </div>
                  ))}
                </div>

                <div style={styles.card}>
                  <div style={styles.sectionTitle}>Best Foods For You 🌟</div>
                  <div style={{ display: "flex", flexWrap: "wrap", gap: 8 }}>
                    {diet.bestFoods.map((food, i) => (
                      <span key={i} style={{ background: COLORS.accentYellow + "44", borderRadius: 20, padding: "6px 12px", fontSize: 13, fontWeight: 600 }}>{food}</span>
                    ))}
                  </div>
                </div>
              </>
            )}
          </div>
        )}

        {/* EXERCISE TAB */}
        {activeTab === 2 && (
          <div>
            <p style={styles.sectionTitle}>Exercise Plan 💪</p>
            {!profileSet ? (
              <div style={{ ...styles.card, textAlign: "center", padding: 30 }}>
                <div style={{ fontSize: 40 }}>🏋️</div>
                <div style={{ fontWeight: 700, marginTop: 8 }}>Set up your profile first!</div>
                <div style={{ color: COLORS.muted, fontSize: 13, marginTop: 4 }}>Go to 🏠 Home tab to enter your details</div>
              </div>
            ) : (
              <>
                <div style={{ ...styles.card, background: COLORS.accent + "15", border: `1.5px solid ${COLORS.accent}` }}>
                  <div style={{ fontWeight: 700, fontSize: 15 }}>👟 Plan for: {weightInfo.cat} BMI</div>
                  <div style={{ color: COLORS.muted, fontSize: 13, marginTop: 4 }}>Tailored to your weight and goals 🎯</div>
                </div>

                <div style={styles.card}>
                  <div style={styles.sectionTitle}>Weekly Exercises 🗓️</div>
                  {exercises.map((ex, i) => (
                    <div key={i} style={styles.exCard}>
                      <div style={{ fontSize: 32, minWidth: 40 }}>{ex.emoji}</div>
                      <div style={{ flex: 1 }}>
                        <div style={{ fontWeight: 700, fontSize: 15 }}>{ex.name}</div>
                        <div style={{ fontSize: 13, color: COLORS.muted }}>{ex.desc}</div>
                      </div>
                      <span style={styles.badge(COLORS.accentBlue)}>{ex.sets}</span>
                    </div>
                  ))}
                </div>

                <div style={{ ...styles.card, background: COLORS.accentYellow + "33" }}>
                  <div style={{ fontWeight: 700, fontSize: 15 }}>🔥 Weekly Schedule</div>
                  <div style={{ marginTop: 8 }}>
                    {["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"].map((day, i) => (
                      <div key={i} style={{ display: "flex", justifyContent: "space-between", padding: "6px 0", borderBottom: `1px solid ${COLORS.light}`, fontSize: 13 }}>
                        <span style={{ fontWeight: 600 }}>{day}</span>
                        <span style={{ color: COLORS.muted }}>{i === 6 ? "😴 Rest & Recovery" : i % 2 === 0 ? exercises[i % exercises.length]?.name : "Active Rest / Stretching"}</span>
                      </div>
                    ))}
                  </div>
                </div>
              </>
            )}
          </div>
        )}

        {/* ALARMS TAB */}
        {activeTab === 3 && (
          <div>
            <p style={styles.sectionTitle}>Set Reminders ⏰</p>
            <div style={styles.card}>
              <div style={styles.label}>Reminder Label</div>
              <input style={styles.input} placeholder="e.g. Drink water, Lunch time..." value={newAlarm.label} onChange={e => setNewAlarm(a => ({ ...a, label: e.target.value }))} />
              <div style={styles.label}>Time</div>
              <input style={styles.input} type="time" value={newAlarm.time} onChange={e => setNewAlarm(a => ({ ...a, time: e.target.value }))} />
              <div style={styles.label}>Type</div>
              <div style={{ display: "flex", gap: 8, marginBottom: 12 }}>
                {[["food", "🍽️ Food"], ["exercise", "💪 Exercise"], ["water", "💧 Water"], ["sleep", "😴 Sleep"]].map(([val, label]) => (
                  <button key={val} onClick={() => setNewAlarm(a => ({ ...a, type: val }))} style={{ flex: 1, padding: "8px 4px", borderRadius: 10, border: `2px solid ${newAlarm.type === val ? COLORS.primary : COLORS.light}`, background: newAlarm.type === val ? COLORS.primary + "22" : "#fff", fontSize: 11, fontWeight: 600, cursor: "pointer", color: newAlarm.type === val ? COLORS.primary : COLORS.muted }}>
                    {label}
                  </button>
                ))}
              </div>
              <button style={styles.btn(COLORS.accentBlue)} onClick={addAlarm}>➕ Add Reminder</button>
            </div>

            {alarms.length === 0 ? (
              <div style={{ ...styles.card, textAlign: "center", padding: 24, color: COLORS.muted }}>
                <div style={{ fontSize: 36 }}>⏰</div>
                <div style={{ marginTop: 8 }}>No reminders yet! Add one above.</div>
              </div>
            ) : (
              <div style={styles.card}>
                <div style={styles.sectionTitle}>Your Reminders</div>
                {alarms.map((alarm, i) => (
                  <div key={alarm.id} style={{ display: "flex", alignItems: "center", justifyContent: "space-between", padding: "10px 0", borderBottom: `1px solid ${COLORS.light}` }}>
                    <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
                      <span style={{ fontSize: 24 }}>{alarm.type === "food" ? "🍽️" : alarm.type === "exercise" ? "💪" : alarm.type === "water" ? "💧" : "😴"}</span>
                      <div>
                        <div style={{ fontWeight: 700, fontSize: 14 }}>{alarm.label}</div>
                        <div style={{ color: COLORS.muted, fontSize: 12 }}>{alarm.time}</div>
                      </div>
                    </div>
                    <button onClick={() => setAlarms(a => a.filter(al => al.id !== alarm.id))} style={{ background: COLORS.accent + "22", color: COLORS.accent, border: "none", borderRadius: 8, padding: "4px 10px", cursor: "pointer", fontSize: 12, fontWeight: 700 }}>✕</button>
                  </div>
                ))}
              </div>
            )}
          </div>
        )}

        {/* COACH TAB */}
        {activeTab === 4 && (
          <div>
            <p style={styles.sectionTitle}>FitBuddy Coach 🤖</p>
            <div style={{ ...styles.card, padding: 0, overflow: "hidden" }}>
              <div style={{ background: `linear-gradient(135deg, ${COLORS.primary}, ${COLORS.accentBlue})`, padding: "12px 16px", display: "flex", alignItems: "center", gap: 10 }}>
                <div style={{ width: 40, height: 40, borderRadius: "50%", background: "#fff", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 22 }}>🤖</div>
                <div>
                  <div style={{ color: "#fff", fontWeight: 700 }}>FitBuddy</div>
                  <div style={{ color: "#fff", opacity: 0.8, fontSize: 12 }}>Your personal coach & friend 💚</div>
                </div>
              </div>
              <div style={{ padding: 12, height: 340, overflowY: "auto", display: "flex", flexDirection: "column", gap: 10 }}>
                {chatMessages.map((msg, i) => (
                  <div key={i} style={{ display: "flex", justifyContent: msg.role === "user" ? "flex-end" : "flex-start" }}>
                    <div style={styles.chatBubble(msg.role === "user")}>{msg.text}</div>
                  </div>
                ))}
                {chatLoading && (
                  <div style={{ display: "flex", justifyContent: "flex-start" }}>
                    <div style={styles.chatBubble(false)}>✨ Thinking...</div>
                  </div>
                )}
                <div ref={chatEndRef} />
              </div>
              <div style={{ padding: 12, borderTop: `1px solid ${COLORS.light}`, display: "flex", gap: 8 }}>
                <input style={{ ...styles.input, marginBottom: 0, flex: 1 }} placeholder="Ask me anything! 💬" value={chatInput} onChange={e => setChatInput(e.target.value)} onKeyDown={e => e.key === "Enter" && handleSendChat()} />
                <button onClick={handleSendChat} style={{ background: COLORS.primary, border: "none", borderRadius: 10, padding: "0 16px", color: "#fff", fontSize: 20, cursor: "pointer" }}>➤</button>
              </div>
            </div>
            <div style={styles.card}>
              <div style={{ fontWeight: 700, marginBottom: 8 }}>💬 Quick Questions</div>
              <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
                {["What should I eat today?", "Give me a motivational speech!", "How many calories am I burning?", "I'm feeling lazy today 😅"].map((q, i) => (
                  <button key={i} onClick={() => { setChatInput(q); }} style={{ background: COLORS.bg, border: `1.5px solid ${COLORS.light}`, borderRadius: 10, padding: "8px 12px", textAlign: "left", fontSize: 13, cursor: "pointer", color: COLORS.text }}>
                    {q}
                  </button>
                ))}
              </div>
            </div>
          </div>
        )}
      </div>

      {/* Tab Bar */}
      <div style={styles.tabBar}>
        {tabs.map((tab, i) => (
          <button key={i} style={styles.tab(activeTab === i)} onClick={() => setActiveTab(i)}>{tab}</button>
        ))}
      </div>
    </div>
  );
}
