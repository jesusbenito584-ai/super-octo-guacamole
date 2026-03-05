import React, { useState } from 'react';
import { Send, Heart, MessageCircle, Sparkles, Settings, LogOut, Plus, Lock, Eye, EyeOff, Users, BarChart3, Shield } from 'lucide-react';

export default function MujeresApp() {
  // ===== AUTENTICACIÓN =====
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const [password, setPassword] = useState('');
  const [showPassword, setShowPassword] = useState(false);
  const [loginError, setLoginError] = useState('');
  const CORRECT_PASSWORD = 'XochiLago2026MX';

  const handleLogin = () => {
    if (password === CORRECT_PASSWORD) {
      setIsAuthenticated(true);
      setLoginError('');
      setPassword('');
    } else {
      setLoginError('Contraseña incorrecta. Intenta de nuevo.');
      setPassword('');
    }
  };

  const handleLogout = () => {
    setIsAuthenticated(false);
    setPassword('');
    setLoginError('');
  };

  // ===== PANEL DE CONTROL =====
  const [activeTab, setActiveTab] = useState('chats');
  const [chats, setChats] = useState([
    { id: 1, name: 'Conversación con Sofía', messages: 12, unread: 3, isPrivate: true, users: 1 },
    { id: 2, name: 'Conversación con Laura', messages: 8, unread: 1, isPrivate: true, users: 1 },
    { id: 3, name: 'Conversación con María', messages: 5, unread: 2, isPrivate: true, users: 1 },
    { id: 4, name: 'Conversación con Daniela', messages: 3, unread: 0, isPrivate: true, users: 1 },
  ]);
  const [selectedChat, setSelectedChat] = useState(chats[0]);
  const [messages, setMessages] = useState([
    { id: 1, author: 'Sofía', text: 'Hola, necesitaba hablar contigo sobre algunas cosas...', time: '14:30', isMe: false },
    { id: 2, author: 'Yo', text: 'Claro, estoy aquí para escucharte. ¿Qué te preocupa? ❤️', time: '14:32', isMe: true },
    { id: 3, author: 'Sofía', text: 'Me siento muy ansiosa últimamente con mi relación...', time: '15:15', isMe: false },
  ]);
  const [inputText, setInputText] = useState('');
  const [newChatName, setNewChatName] = useState('');
  const [showNewChat, setShowNewChat] = useState(false);

  const stats = {
    totalUsers: 47,
    activeChats: 4,
    privateChats: 4,
    unreadMessages: 6,
  };

  const handleSendMessage = () => {
    if (inputText.trim()) {
      const newMessage = {
        id: messages.length + 1,
        author: 'Yo',
        text: inputText,
        time: new Date().toLocaleTimeString('es-ES', { hour: '2-digit', minute: '2-digit' }),
        isMe: true,
      };
      setMessages([...messages, newMessage]);
      setInputText('');
    }
  };

  const createNewChat = () => {
    if (newChatName.trim()) {
      const newChat = {
        id: chats.length + 1,
        name: newChatName,
        messages: 0,
        unread: 0,
        isPrivate: true,
        users: 1,
      };
      setChats([...chats, newChat]);
      setSelectedChat(newChat);
      setNewChatName('');
      setShowNewChat(false);
    }
  };

  const topics = [
    { icon: '💔', label: 'Relaciones', color: 'from-rose-400 to-pink-400' },
    { icon: '💪', label: 'Autoestima', color: 'from-amber-400 to-orange-400' },
    { icon: '😰', label: 'Ansiedad', color: 'from-blue-400 to-cyan-400' },
    { icon: '👨‍👩‍👧', label: 'Familia', color: 'from-green-400 to-emerald-400' },
    { icon: '💼', label: 'Trabajo', color: 'from-purple-400 to-violet-400' },
    { icon: '✨', label: 'Crecimiento', color: 'from-yellow-400 to-amber-400' },
  ];

  // ===== PANTALLA DE LOGIN =====
  if (!isAuthenticated) {
    return (
      <div className="h-screen w-screen bg-gradient-to-br from-slate-900 via-rose-900 to-purple-900 flex items-center justify-center font-['Poppins']">
        <div className="w-full max-w-md px-8">
          {/* Logo */}
          <div className="text-center mb-12">
            <div className="flex justify-center mb-4">
              <div className="w-16 h-16 rounded-full bg-gradient-to-br from-rose-400 to-pink-400 flex items-center justify-center text-white text-3xl shadow-2xl shadow-rose-500/50">
                ♀
              </div>
            </div>
            <h1 className="text-4xl font-bold text-white mb-2">
              <span className="bg-gradient-to-r from-rose-300 to-pink-300 bg-clip-text text-transparent">
                Espacio Seguro
              </span>
            </h1>
            <p className="text-rose-200 text-sm">Sin juzgar • Para mujeres</p>
          </div>

          {/* Formulario */}
          <div className="bg-white/10 backdrop-blur-xl border border-white/20 rounded-2xl p-8 space-y-6 shadow-2xl">
            <div>
              <label className="text-white text-sm font-semibold mb-3 block">
                <Lock className="inline mr-2" size={16} />
                Contraseña
              </label>
              <div className="relative">
                <input
                  type={showPassword ? 'text' : 'password'}
                  value={password}
                  onChange={(e) => setPassword(e.target.value)}
                  onKeyPress={(e) => e.key === 'Enter' && handleLogin()}
                  placeholder="Ingresa tu contraseña"
                  className="w-full px-5 py-3 bg-white/5 border border-white/20 rounded-lg text-white placeholder-white/40 focus:outline-none focus:border-rose-400 focus:ring-2 focus:ring-rose-400/30 transition-all"
                />
                <button
                  onClick={() => setShowPassword(!showPassword)}
                  className="absolute right-4 top-1/2 transform -translate-y-1/2 text-white/60 hover:text-white transition-colors"
                >
                  {showPassword ? <EyeOff size={20} /> : <Eye size={20} />}
                </button>
              </div>
            </div>

            {loginError && (
              <div className="bg-red-500/20 border border-red-500/50 rounded-lg p-3">
                <p className="text-red-200 text-sm">{loginError}</p>
              </div>
            )}

            <button
              onClick={handleLogin}
              className="w-full bg-gradient-to-r from-rose-400 to-pink-400 hover:from-rose-500 hover:to-pink-500 text-white font-semibold py-3 rounded-lg transition-all hover:shadow-lg hover:shadow-rose-500/50 transform hover:scale-105"
            >
              Acceder al Panel
            </button>

            <p className="text-white/50 text-xs text-center">
              Acceso restringido solo para personal autorizado
            </p>
          </div>

          {/* Footer */}
          <div className="text-center mt-8">
            <p className="text-white/40 text-xs">
              Espacio Seguro • Sin juzgamientos • Confidencial
            </p>
          </div>
        </div>
      </div>
    );
  }

  // ===== PANEL DE CONTROL (AUTENTICADO) =====
  return (
    <div className="h-screen bg-gradient-to-br from-slate-50 via-rose-50 to-amber-50 flex overflow-hidden font-['Poppins']">
      {/* Sidebar */}
      <div className="w-80 bg-white/80 backdrop-blur-md border-r border-rose-100/30 flex flex-col">
        {/* Header */}
        <div className="p-6 border-b border-rose-100/20">
          <div className="flex items-center gap-3 mb-4">
            <div className="w-10 h-10 rounded-full bg-gradient-to-br from-rose-400 to-pink-400 flex items-center justify-center text-white font-bold text-lg">
              ♀
            </div>
            <div>
              <h1 className="text-xl font-bold text-gray-800">Espacio Seguro</h1>
              <p className="text-xs text-blue-600 font-semibold">🔐 Panel del Sexólogo</p>
            </div>
          </div>
        </div>

        {/* Tabs */}
        <div className="flex gap-2 px-4 py-4 border-b border-rose-100/20">
          <button
            onClick={() => setActiveTab('chats')}
            className={`flex-1 py-2 px-3 rounded-lg font-medium text-sm transition-all ${
              activeTab === 'chats'
                ? 'bg-gradient-to-r from-rose-400 to-pink-400 text-white'
                : 'text-gray-600 hover:bg-gray-100'
            }`}
          >
            <MessageCircle size={16} className="inline mr-2" />
            Chats
          </button>
          <button
            onClick={() => setActiveTab('stats')}
            className={`flex-1 py-2 px-3 rounded-lg font-medium text-sm transition-all ${
              activeTab === 'stats'
                ? 'bg-gradient-to-r from-rose-400 to-pink-400 text-white'
                : 'text-gray-600 hover:bg-gray-100'
            }`}
          >
            <BarChart3 size={16} className="inline mr-2" />
            Estadísticas
          </button>
        </div>

        {/* Contenido del Tab */}
        {activeTab === 'chats' && (
          <>
            {/* New Chat Button */}
            <div className="p-4">
              <button
                onClick={() => setShowNewChat(!showNewChat)}
                className="w-full bg-gradient-to-r from-rose-400 to-pink-400 hover:from-rose-500 hover:to-pink-500 text-white rounded-xl py-3 font-medium flex items-center justify-center gap-2 transition-all hover:shadow-lg hover:shadow-rose-200"
              >
                <Plus size={20} />
                Nuevo Chat
              </button>
            </div>

            {/* New Chat Input */}
            {showNewChat && (
              <div className="px-4 pb-4 space-y-2">
                <input
                  type="text"
                  placeholder="Ej: 'Conversación con Ana'"
                  value={newChatName}
                  onChange={(e) => setNewChatName(e.target.value)}
                  onKeyPress={(e) => e.key === 'Enter' && createNewChat()}
                  className="w-full px-4 py-2 border border-rose-200 rounded-lg focus:outline-none focus:border-rose-400 focus:ring-2 focus:ring-rose-100"
                />
                <button
                  onClick={createNewChat}
                  className="w-full bg-gray-100 hover:bg-gray-200 text-gray-700 rounded-lg py-2 transition-colors"
                >
                  Crear
                </button>
              </div>
            )}

            {/* Chats List */}
            <div className="flex-1 overflow-y-auto px-2 space-y-2">
              {chats.map((chat) => (
                <button
                  key={chat.id}
                  onClick={() => setSelectedChat(chat)}
                  className={`w-full text-left p-4 rounded-xl transition-all ${
                    selectedChat?.id === chat.id
                      ? 'bg-gradient-to-r from-blue-100 to-cyan-100 border-l-4 border-blue-400'
                      : 'hover:bg-gray-50'
                  }`}
                >
                  <div className="flex items-center justify-between">
                    <div className="flex items-center gap-2">
                      <span>🔒</span>
                      <p className="font-medium text-gray-800 text-sm">{chat.name}</p>
                    </div>
                    {chat.unread > 0 && (
                      <span className="bg-rose-400 text-white text-xs rounded-full w-5 h-5 flex items-center justify-center">
                        {chat.unread}
                      </span>
                    )}
                  </div>
                  <p className="text-xs text-gray-500 mt-1 ml-6">Solo tú y ella</p>
                </button>
              ))}
            </div>
          </>
        )}

        {activeTab === 'stats' && (
          <div className="flex-1 overflow-y-auto p-4 space-y-4">
            <div className="bg-gradient-to-br from-blue-100 to-blue-50 rounded-lg p-4">
              <p className="text-xs text-blue-600 font-semibold mb-1">Usuarias totales</p>
              <p className="text-3xl font-bold text-blue-900">{stats.totalUsers}</p>
            </div>
            <div className="bg-gradient-to-br from-rose-100 to-rose-50 rounded-lg p-4">
              <p className="text-xs text-rose-600 font-semibold mb-1">Chats activos</p>
              <p className="text-3xl font-bold text-rose-900">{stats.activeChats}</p>
            </div>
            <div className="bg-gradient-to-br from-purple-100 to-purple-50 rounded-lg p-4">
              <p className="text-xs text-purple-600 font-semibold mb-1">Chats privados</p>
              <p className="text-3xl font-bold text-purple-900">{stats.privateChats}</p>
            </div>
            <div className="bg-gradient-to-br from-amber-100 to-amber-50 rounded-lg p-4">
              <p className="text-xs text-amber-600 font-semibold mb-1">Mensajes sin leer</p>
              <p className="text-3xl font-bold text-amber-900">{stats.unreadMessages}</p>
            </div>
          </div>
        )}

        {/* Footer */}
        <div className="border-t border-rose-100/20 p-4">
          <button
            onClick={handleLogout}
            className="w-full flex items-center gap-3 p-3 text-gray-600 hover:bg-gray-50 rounded-lg transition-colors border border-gray-200"
          >
            <LogOut size={18} />
            <span className="text-sm">Cerrar sesión</span>
          </button>
        </div>
      </div>

      {/* Main Chat Area */}
      <div className="flex-1 flex flex-col">
        {/* Chat Header */}
        <div className="bg-white/60 backdrop-blur-md border-b border-rose-100/20 px-8 py-4 flex items-center justify-between">
          <div className="flex items-center gap-4">
            <div className="w-12 h-12 rounded-full bg-gradient-to-br from-blue-400 to-cyan-400 flex items-center justify-center text-white text-xl">
              🔒
            </div>
            <div>
              <h2 className="text-xl font-bold text-gray-800">{selectedChat?.name}</h2>
              <p className="text-xs text-gray-500">
                🔒 Espacio seguro y sin juzgamientos
              </p>
            </div>
          </div>
          <Heart size={24} className="text-rose-400 cursor-pointer hover:text-rose-500 transition-colors" />
        </div>

        {/* Messages Area */}
        <div className="flex-1 overflow-y-auto p-8 space-y-4">
          {messages.map((msg) => (
            <div key={msg.id} className={`flex ${msg.isMe ? 'justify-end' : 'justify-start'}`}>
              <div
                className={`max-w-xs px-5 py-3 rounded-2xl ${
                  msg.isMe
                    ? 'bg-gradient-to-r from-rose-400 to-pink-400 text-white rounded-br-none'
                    : 'bg-gray-100 text-gray-800 rounded-bl-none'
                }`}
              >
                {!msg.isMe && <p className="font-medium text-sm mb-1">{msg.author}</p>}
                <p className="text-sm leading-relaxed">{msg.text}</p>
                <p className={`text-xs mt-2 ${msg.isMe ? 'text-rose-100' : 'text-gray-500'}`}>
                  {msg.time}
                </p>
              </div>
            </div>
          ))}
        </div>

        {/* Topics Quick Access */}
        <div className="px-8 pb-6">
          <p className="text-xs font-semibold text-gray-600 mb-3">TEMAS POPULARES</p>
          <div className="grid grid-cols-6 gap-2">
            {topics.map((topic) => (
              <button
                key={topic.label}
                className={`bg-gradient-to-br ${topic.color} hover:shadow-lg transition-all rounded-lg p-3 text-center hover:scale-105`}
              >
                <span className="text-2xl block mb-1">{topic.icon}</span>
                <span className="text-white text-xs font-medium">{topic.label}</span>
              </button>
            ))}
          </div>
        </div>

        {/* Input Area */}
        <div className="bg-white/60 backdrop-blur-md border-t border-rose-100/20 px-8 py-6">
          <div className="flex gap-3">
            <input
              type="text"
              placeholder="Tu acompañamiento como sexólogo..."
              value={inputText}
              onChange={(e) => setInputText(e.target.value)}
              onKeyPress={(e) => e.key === 'Enter' && handleSendMessage()}
              className="flex-1 px-5 py-3 border border-rose-200 rounded-2xl focus:outline-none focus:border-rose-400 focus:ring-2 focus:ring-rose-100 transition-all"
            />
            <button
              onClick={handleSendMessage}
              className="bg-gradient-to-r from-rose-400 to-pink-400 hover:from-rose-500 hover:to-pink-500 text-white rounded-2xl px-6 py-3 flex items-center justify-center gap-2 transition-all hover:shadow-lg hover:shadow-rose-200"
            >
              <Send size={20} />
            </button>
          </div>
          <p className="text-xs text-gray-500 mt-2">
            <span className="text-blue-600 font-semibold">🔒 Espacio Seguro:</span> Sin juzgamientos, total confidencialidad
          </p>
        </div>
      </div>
    </div>
  );
}
