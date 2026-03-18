# Life Manager App — AI Assistant Upgrade
> Full offline + online AI assistant with access to all app data.
> Paste each file into its path inside `life_manager_app/lib/`.

---

## UPGRADE SUMMARY

| Feature | How It Works |
|---|---|
| Offline AI | Google Gemma 2B runs on-device via `flutter_gemma` |
| Online AI | Gemini 1.5 Flash API (free tier) via HTTP |
| Auto-switching | `ConnectivityService` detects internet; `AIService` routes automatically |
| App data context | `AppContextService` compiles tasks/notes/finances/birthdays into the AI system prompt |
| Chat UI | Full message history, typing indicator, model badge showing online/offline |
| First-run | `ModelDownloadScreen` guides user to download Gemma model once (~1.5 GB) |

---

## 1. Updated `pubspec.yaml`

```yaml
name: life_manager_app
description: Personal life management app — offline, AI assistant, notifications.

publish_to: 'none'
version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter

  # Storage & UI
  cupertino_icons: ^1.0.2
  shared_preferences: ^2.2.2
  flutter_local_notifications: ^17.0.0
  intl: ^0.18.1
  timezone: ^0.9.2

  # Networking
  connectivity_plus: ^6.0.3
  http: ^1.2.1

  # File system (for AI model storage)
  path_provider: ^2.1.3

  # Offline AI — on-device Gemma inference
  flutter_gemma: ^0.3.0

flutter:
  uses-material-design: true
```

---

## 2. Updated `core/constants.dart`

```dart
class AppConstants {
  static const String appName = 'Life Manager';

  // SharedPreferences keys — data
  static const String tasksKey = 'tasks';
  static const String notesKey = 'notes';
  static const String financesKey = 'finances';
  static const String birthdaysKey = 'birthdays';

  // SharedPreferences keys — AI
  static const String geminiApiKeyPref = 'gemini_api_key';
  static const String modelDownloadedPref = 'gemma_model_downloaded';
  static const String chatHistoryKey = 'chat_history';

  // Notification channel
  static const String notificationChannelId = 'life_manager_channel';
  static const String notificationChannelName = 'Life Manager Notifications';
  static const String notificationChannelDesc = 'Reminders for tasks and birthdays';

  // Gemini API
  static const String geminiEndpoint =
      'https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent';

  // Gemma model filename (place in app documents directory)
  static const String gemmaModelFileName = 'gemma-2b-it-gpu-int4.bin';

  // Gemma model download URL (official HuggingFace — user must accept licence first)
  static const String gemmaModelUrl =
      'https://huggingface.co/google/gemma-2b-it-gpu-int4/resolve/main/gemma-2b-it-gpu-int4.bin';
}
```

---

## 3. `models/chat_message.dart`

```dart
import 'dart:convert';

enum MessageRole { user, assistant, system }

class ChatMessage {
  final String id;
  final MessageRole role;
  final String content;
  final DateTime timestamp;
  final bool isOffline; // was this message answered by local model?

  ChatMessage({
    required this.id,
    required this.role,
    required this.content,
    required this.timestamp,
    this.isOffline = false,
  });

  Map<String, dynamic> toMap() => {
        'id': id,
        'role': role.name,
        'content': content,
        'timestamp': timestamp.toIso8601String(),
        'isOffline': isOffline,
      };

  factory ChatMessage.fromMap(Map<String, dynamic> map) => ChatMessage(
        id: map['id'],
        role: MessageRole.values.firstWhere((r) => r.name == map['role']),
        content: map['content'],
        timestamp: DateTime.parse(map['timestamp']),
        isOffline: map['isOffline'] ?? false,
      );

  String toJson() => jsonEncode(toMap());
  factory ChatMessage.fromJson(String source) =>
      ChatMessage.fromMap(jsonDecode(source));

  /// Returns a user/assistant message — for building Gemini request body
  Map<String, dynamic> toGeminiPart() => {
        'role': role == MessageRole.user ? 'user' : 'model',
        'parts': [
          {'text': content}
        ],
      };
}
```

---

## 4. `services/connectivity_service.dart`

```dart
import 'dart:async';
import 'package:connectivity_plus/connectivity_plus.dart';

class ConnectivityService {
  static final ConnectivityService _instance = ConnectivityService._internal();
  factory ConnectivityService() => _instance;
  ConnectivityService._internal();

  final Connectivity _connectivity = Connectivity();
  bool _isOnline = false;

  bool get isOnline => _isOnline;

  late StreamSubscription<List<ConnectivityResult>> _subscription;

  /// Call once in main() before runApp()
  Future<void> init() async {
    final results = await _connectivity.checkConnectivity();
    _isOnline = _hasInternet(results);

    _subscription = _connectivity.onConnectivityChanged.listen((results) {
      _isOnline = _hasInternet(results);
    });
  }

  bool _hasInternet(List<ConnectivityResult> results) {
    return results.any((r) =>
        r == ConnectivityResult.mobile ||
        r == ConnectivityResult.wifi ||
        r == ConnectivityResult.ethernet);
  }

  /// Stream for widgets that need to react to changes
  Stream<bool> get onlineStream => _connectivity.onConnectivityChanged
      .map((results) => _hasInternet(results));

  void dispose() => _subscription.cancel();
}
```

---

## 5. `services/app_context_service.dart`

```dart
import 'package:intl/intl.dart';
import '../models/task.dart';
import '../models/note.dart';
import '../models/finance.dart';
import '../models/birthday.dart';
import 'storage_service.dart';

/// Builds a rich context string from all app data
/// to inject into the AI system prompt.
class AppContextService {
  final _storage = StorageService();
  final _dateFmt = DateFormat('d MMM yyyy');

  Future<String> buildContext() async {
    final tasks = await _storage.loadTasks();
    final notes = await _storage.loadNotes();
    final finances = await _storage.loadFinances();
    final birthdays = await _storage.loadBirthdays();

    final buffer = StringBuffer();
    buffer.writeln('=== USER DATA CONTEXT (today: ${_dateFmt.format(DateTime.now())}) ===\n');

    // Tasks
    buffer.writeln('--- TASKS ---');
    final pending = tasks.where((t) => !t.isDone).toList();
    final done = tasks.where((t) => t.isDone).toList();
    if (tasks.isEmpty) {
      buffer.writeln('No tasks.');
    } else {
      for (final t in pending) {
        final due = t.dueDate != null ? ' (due ${_dateFmt.format(t.dueDate!)})' : '';
        buffer.writeln('[PENDING] ${t.title}$due${t.description != null ? ' — ${t.description}' : ''}');
      }
      for (final t in done) {
        buffer.writeln('[DONE] ${t.title}');
      }
    }

    // Notes
    buffer.writeln('\n--- NOTES ---');
    if (notes.isEmpty) {
      buffer.writeln('No notes.');
    } else {
      for (final n in notes) {
        buffer.writeln('• "${n.title}": ${n.body.length > 120 ? '${n.body.substring(0, 120)}...' : n.body}');
      }
    }

    // Finances
    buffer.writeln('\n--- FINANCES ---');
    if (finances.isEmpty) {
      buffer.writeln('No financial entries.');
    } else {
      double income = 0, expenses = 0;
      for (final f in finances) {
        if (f.type == TransactionType.income) {
          income += f.amount;
        } else {
          expenses += f.amount;
        }
      }
      final balance = income - expenses;
      buffer.writeln('Total income: R${income.toStringAsFixed(2)}');
      buffer.writeln('Total expenses: R${expenses.toStringAsFixed(2)}');
      buffer.writeln('Net balance: R${balance.toStringAsFixed(2)}');
      buffer.writeln('Recent transactions:');
      final recent = finances.take(5).toList();
      for (final f in recent) {
        final sign = f.type == TransactionType.income ? '+' : '-';
        buffer.writeln('  $sign R${f.amount.toStringAsFixed(2)} — ${f.label} (${_dateFmt.format(f.date)})');
      }
    }

    // Birthdays
    buffer.writeln('\n--- BIRTHDAYS ---');
    if (birthdays.isEmpty) {
      buffer.writeln('No birthdays saved.');
    } else {
      final sorted = [...birthdays]..sort((a, b) => a.daysUntil.compareTo(b.daysUntil));
      for (final b in sorted) {
        final when = b.isToday ? 'TODAY!' : b.daysUntil == 1 ? 'tomorrow' : 'in ${b.daysUntil} days';
        buffer.writeln('• ${b.name} — ${DateFormat('d MMMM').format(b.date)} ($when)');
      }
    }

    buffer.writeln('\n=== END OF USER DATA ===');
    return buffer.toString();
  }
}
```

---

## 6. `services/local_ai_service.dart`

```dart
import 'dart:io';
import 'package:flutter_gemma/flutter_gemma.dart';
import 'package:path_provider/path_provider.dart';
import '../core/constants.dart';

/// Runs Google Gemma 2B on-device for fully offline AI responses.
class LocalAIService {
  static final LocalAIService _instance = LocalAIService._internal();
  factory LocalAIService() => _instance;
  LocalAIService._internal();

  GemmaModel? _model;
  bool _isReady = false;

  bool get isReady => _isReady;

  Future<String> get modelPath async {
    final dir = await getApplicationDocumentsDirectory();
    return '${dir.path}/${AppConstants.gemmaModelFileName}';
  }

  Future<bool> isModelDownloaded() async {
    final path = await modelPath;
    return File(path).existsSync();
  }

  Future<void> init() async {
    if (_isReady) return;
    final path = await modelPath;
    if (!File(path).existsSync()) return;

    try {
      _model = await GemmaModel.create(
        modelPath: path,
        maxTokens: 1024,
      );
      _isReady = true;
    } catch (e) {
      _isReady = false;
    }
  }

  /// Generate a response given a full conversation prompt
  Future<String> generate(String prompt) async {
    if (_model == null || !_isReady) {
      return 'Offline AI is not ready. Please download the Gemma model from the Assistant settings.';
    }
    try {
      final result = await _model!.generateText(prompt);
      return result.trim();
    } catch (e) {
      return 'Local AI error: $e';
    }
  }

  void dispose() {
    _model = null;
    _isReady = false;
  }
}
```

---

## 7. `services/online_ai_service.dart`

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;
import 'package:shared_preferences/shared_preferences.dart';
import '../core/constants.dart';
import '../models/chat_message.dart';

/// Calls Google Gemini 1.5 Flash API for online AI responses.
class OnlineAIService {
  static final OnlineAIService _instance = OnlineAIService._internal();
  factory OnlineAIService() => _instance;
  OnlineAIService._internal();

  Future<String?> getApiKey() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getString(AppConstants.geminiApiKeyPref);
  }

  Future<void> saveApiKey(String key) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString(AppConstants.geminiApiKeyPref, key);
  }

  /// Send a conversation to Gemini and return the reply.
  /// [systemPrompt] is prepended as a user turn with model acknowledgement.
  /// [history] is the visible chat history (user + assistant turns).
  /// [userMessage] is the latest user message.
  Future<String> chat({
    required String systemPrompt,
    required List<ChatMessage> history,
    required String userMessage,
  }) async {
    final apiKey = await getApiKey();
    if (apiKey == null || apiKey.trim().isEmpty) {
      return 'No Gemini API key set. Go to Assistant → Settings to add your key.';
    }

    // Build contents array
    final contents = <Map<String, dynamic>>[];

    // Inject system context as a priming exchange
    contents.add({
      'role': 'user',
      'parts': [{'text': systemPrompt}],
    });
    contents.add({
      'role': 'model',
      'parts': [{'text': 'Understood. I am your Life Manager AI assistant. I have your data context and am ready to help.'}],
    });

    // Add visible history (last 10 messages to stay within token limits)
    final recentHistory = history.length > 10 ? history.sublist(history.length - 10) : history;
    for (final msg in recentHistory) {
      if (msg.role == MessageRole.system) continue;
      contents.add(msg.toGeminiPart());
    }

    // Add current user message
    contents.add({
      'role': 'user',
      'parts': [{'text': userMessage}],
    });

    try {
      final response = await http.post(
        Uri.parse('${AppConstants.geminiEndpoint}?key=$apiKey'),
        headers: {'Content-Type': 'application/json'},
        body: jsonEncode({
          'contents': contents,
          'generationConfig': {
            'temperature': 0.7,
            'maxOutputTokens': 1024,
          },
        }),
      ).timeout(const Duration(seconds: 30));

      if (response.statusCode == 200) {
        final data = jsonDecode(response.body);
        final text = data['candidates']?[0]?['content']?['parts']?[0]?['text'];
        return text?.toString().trim() ?? 'No response from Gemini.';
      } else if (response.statusCode == 401 || response.statusCode == 403) {
        return 'Invalid API key. Please check your Gemini API key in Assistant settings.';
      } else {
        final error = jsonDecode(response.body);
        return 'Gemini error (${response.statusCode}): ${error['error']?['message'] ?? 'Unknown error'}';
      }
    } catch (e) {
      return 'Network error: $e';
    }
  }
}
```

---

## 8. `services/ai_service.dart`

```dart
import '../models/chat_message.dart';
import 'connectivity_service.dart';
import 'local_ai_service.dart';
import 'online_ai_service.dart';
import 'app_context_service.dart';

enum AIMode { online, offline, unavailable }

class AIService {
  static final AIService _instance = AIService._internal();
  factory AIService() => _instance;
  AIService._internal();

  final _connectivity = ConnectivityService();
  final _local = LocalAIService();
  final _online = OnlineAIService();
  final _context = AppContextService();

  AIMode get currentMode {
    if (_connectivity.isOnline) return AIMode.online;
    if (_local.isReady) return AIMode.offline;
    return AIMode.unavailable;
  }

  String get modeLabel {
    switch (currentMode) {
      case AIMode.online:
        return '🌐 Gemini (Online)';
      case AIMode.offline:
        return '📱 Gemma (Offline)';
      case AIMode.unavailable:
        return '⚠️ AI Unavailable';
    }
  }

  bool get isOffline => currentMode == AIMode.offline;

  Future<String> chat({
    required List<ChatMessage> history,
    required String userMessage,
  }) async {
    final contextData = await _context.buildContext();

    final systemPrompt = '''
You are a personal Life Manager AI assistant. You are helpful, concise, and proactive.
You have access to the user's personal data below. Use it to give personalised answers.
When asked to add or manage tasks/notes/finances/birthdays, explain clearly what you suggest.
Keep responses friendly and to the point. Use plain text — no markdown.

$contextData
''';

    switch (currentMode) {
      case AIMode.online:
        return _online.chat(
          systemPrompt: systemPrompt,
          history: history,
          userMessage: userMessage,
        );
      case AIMode.offline:
        final fullPrompt = '$systemPrompt\n\nUser: $userMessage\nAssistant:';
        return _local.generate(fullPrompt);
      case AIMode.unavailable:
        return 'No AI available. Connect to the internet or download the offline Gemma model from Assistant settings.';
    }
  }

  Future<void> initLocalAI() => _local.init();
}
```

---

## 9. `screens/model_download_screen.dart`

```dart
import 'dart:io';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'package:path_provider/path_provider.dart';
import 'package:shared_preferences/shared_preferences.dart';
import '../core/constants.dart';

class ModelDownloadScreen extends StatefulWidget {
  const ModelDownloadScreen({super.key});

  @override
  State<ModelDownloadScreen> createState() => _ModelDownloadScreenState();
}

class _ModelDownloadScreenState extends State<ModelDownloadScreen> {
  double _progress = 0.0;
  bool _isDownloading = false;
  bool _isDone = false;
  String _statusText = 'The offline Gemma 2B model (~1.5 GB) lets the AI work without internet.';

  Future<void> _startDownload() async {
    setState(() {
      _isDownloading = true;
      _statusText = 'Downloading Gemma model...';
    });

    try {
      final dir = await getApplicationDocumentsDirectory();
      final filePath = '${dir.path}/${AppConstants.gemmaModelFileName}';
      final file = File(filePath);

      final request = http.Request('GET', Uri.parse(AppConstants.gemmaModelUrl));
      final response = await request.send();

      if (response.statusCode != 200) {
        setState(() {
          _isDownloading = false;
          _statusText = 'Download failed (${response.statusCode}). Check your internet connection.';
        });
        return;
      }

      final total = response.contentLength ?? 0;
      int received = 0;
      final sink = file.openWrite();

      await for (final chunk in response.stream) {
        sink.add(chunk);
        received += chunk.length;
        if (total > 0) {
          setState(() => _progress = received / total);
        }
      }
      await sink.close();

      final prefs = await SharedPreferences.getInstance();
      await prefs.setBool(AppConstants.modelDownloadedPref, true);

      setState(() {
        _isDone = true;
        _isDownloading = false;
        _statusText = 'Gemma model downloaded and ready!';
      });
    } catch (e) {
      setState(() {
        _isDownloading = false;
        _statusText = 'Error: $e';
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black,
      appBar: AppBar(
        title: const Text('Offline AI Model'),
        backgroundColor: Colors.black,
      ),
      body: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          crossAxisAlignment: CrossAxisAlignment.center,
          children: [
            Icon(
              _isDone ? Icons.check_circle_outline : Icons.memory,
              size: 64,
              color: _isDone ? Colors.greenAccent : Colors.deepPurpleAccent,
            ),
            const SizedBox(height: 24),
            const Text(
              'Offline AI (Gemma 2B)',
              style: TextStyle(
                color: Colors.white,
                fontSize: 22,
                fontWeight: FontWeight.bold,
              ),
            ),
            const SizedBox(height: 12),
            Text(
              _statusText,
              textAlign: TextAlign.center,
              style: const TextStyle(color: Colors.white60, fontSize: 14),
            ),
            const SizedBox(height: 32),
            if (_isDownloading) ...[
              LinearProgressIndicator(
                value: _progress > 0 ? _progress : null,
                backgroundColor: Colors.grey[800],
                color: Colors.deepPurpleAccent,
                minHeight: 8,
                borderRadius: BorderRadius.circular(4),
              ),
              const SizedBox(height: 12),
              Text(
                _progress > 0
                    ? '${(_progress * 100).toStringAsFixed(1)}%'
                    : 'Connecting...',
                style: const TextStyle(color: Colors.white54),
              ),
            ] else if (!_isDone) ...[
              ElevatedButton.icon(
                style: ElevatedButton.styleFrom(
                  backgroundColor: Colors.deepPurple,
                  padding: const EdgeInsets.symmetric(horizontal: 28, vertical: 14),
                  shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
                ),
                onPressed: _startDownload,
                icon: const Icon(Icons.download),
                label: const Text('Download Model (1.5 GB)', style: TextStyle(fontSize: 16)),
              ),
              const SizedBox(height: 12),
              const Text(
                'Note: You must accept Google\'s Gemma licence at huggingface.co/google/gemma-2b-it-gpu-int4 before downloading.',
                textAlign: TextAlign.center,
                style: TextStyle(color: Colors.white30, fontSize: 11),
              ),
            ] else ...[
              ElevatedButton.icon(
                style: ElevatedButton.styleFrom(
                  backgroundColor: Colors.green[800],
                  padding: const EdgeInsets.symmetric(horizontal: 28, vertical: 14),
                  shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
                ),
                onPressed: () => Navigator.pop(context),
                icon: const Icon(Icons.arrow_back),
                label: const Text('Back to App'),
              ),
            ],
          ],
        ),
      ),
    );
  }
}
```

---

## 10. `screens/assistant_screen.dart`

```dart
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';
import '../core/constants.dart';
import '../models/chat_message.dart';
import '../services/ai_service.dart';
import '../services/online_ai_service.dart';
import 'model_download_screen.dart';
import 'dart:convert';

class AssistantScreen extends StatefulWidget {
  const AssistantScreen({super.key});

  @override
  State<AssistantScreen> createState() => _AssistantScreenState();
}

class _AssistantScreenState extends State<AssistantScreen> {
  final _ai = AIService();
  final _online = OnlineAIService();
  final _scrollController = ScrollController();
  final _inputController = TextEditingController();
  List<ChatMessage> _messages = [];
  bool _isLoading = false;

  @override
  void initState() {
    super.initState();
    _loadHistory();
    _addWelcome();
  }

  Future<void> _loadHistory() async {
    final prefs = await SharedPreferences.getInstance();
    final raw = prefs.getStringList(AppConstants.chatHistoryKey) ?? [];
    if (raw.isNotEmpty) {
      setState(() {
        _messages = raw.map((e) => ChatMessage.fromJson(e)).toList();
      });
    }
  }

  Future<void> _saveHistory() async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setStringList(
      AppConstants.chatHistoryKey,
      _messages.map((m) => m.toJson()).toList(),
    );
  }

  void _addWelcome() {
    if (_messages.isEmpty) {
      _messages.add(ChatMessage(
        id: '0',
        role: MessageRole.assistant,
        content: 'Hi! I\'m your Life Manager assistant.\n\nI can see your tasks, notes, finances, and birthdays. Ask me anything — like "What\'s due soon?", "Summarise my finances", or "Whose birthday is coming up?"',
        timestamp: DateTime.now(),
      ));
    }
  }

  Future<void> _sendMessage() async {
    final text = _inputController.text.trim();
    if (text.isEmpty || _isLoading) return;

    _inputController.clear();

    final userMsg = ChatMessage(
      id: DateTime.now().millisecondsSinceEpoch.toString(),
      role: MessageRole.user,
      content: text,
      timestamp: DateTime.now(),
    );

    setState(() {
      _messages.add(userMsg);
      _isLoading = true;
    });

    _scrollToBottom();

    final isOffline = _ai.isOffline;
    final reply = await _ai.chat(
      history: _messages.where((m) => m.role != MessageRole.system).toList(),
      userMessage: text,
    );

    final assistantMsg = ChatMessage(
      id: (DateTime.now().millisecondsSinceEpoch + 1).toString(),
      role: MessageRole.assistant,
      content: reply,
      timestamp: DateTime.now(),
      isOffline: isOffline,
    );

    setState(() {
      _messages.add(assistantMsg);
      _isLoading = false;
    });

    await _saveHistory();
    _scrollToBottom();
  }

  void _scrollToBottom() {
    WidgetsBinding.instance.addPostFrameCallback((_) {
      if (_scrollController.hasClients) {
        _scrollController.animateTo(
          _scrollController.position.maxScrollExtent,
          duration: const Duration(milliseconds: 300),
          curve: Curves.easeOut,
        );
      }
    });
  }

  void _clearChat() {
    setState(() {
      _messages.clear();
      _addWelcome();
    });
    _saveHistory();
  }

  Future<void> _showSettings() async {
    final keyCtrl = TextEditingController();
    final existing = await _online.getApiKey();
    if (existing != null) keyCtrl.text = existing;

    await showDialog(
      context: context,
      builder: (ctx) => AlertDialog(
        backgroundColor: Colors.grey[900],
        title: const Text('AI Settings', style: TextStyle(color: Colors.white)),
        content: Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text('Gemini API Key (for online mode):', style: TextStyle(color: Colors.white70, fontSize: 13)),
            const SizedBox(height: 6),
            TextField(
              controller: keyCtrl,
              style: const TextStyle(color: Colors.white, fontSize: 13),
              obscureText: true,
              decoration: InputDecoration(
                hintText: 'AIza...',
                hintStyle: const TextStyle(color: Colors.white24),
                filled: true,
                fillColor: Colors.grey[800],
                border: OutlineInputBorder(borderRadius: BorderRadius.circular(8), borderSide: BorderSide.none),
              ),
            ),
            const SizedBox(height: 6),
            const Text(
              'Get a free key at aistudio.google.com',
              style: TextStyle(color: Colors.white38, fontSize: 11),
            ),
            const SizedBox(height: 16),
            GestureDetector(
              onTap: () {
                Navigator.pop(ctx);
                Navigator.push(context, MaterialPageRoute(builder: (_) => const ModelDownloadScreen()));
              },
              child: const Row(
                children: [
                  Icon(Icons.memory, size: 16, color: Colors.deepPurpleAccent),
                  SizedBox(width: 8),
                  Text('Manage Offline Model', style: TextStyle(color: Colors.deepPurpleAccent, fontSize: 13)),
                ],
              ),
            ),
          ],
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(ctx),
            child: const Text('Cancel', style: TextStyle(color: Colors.white38)),
          ),
          ElevatedButton(
            style: ElevatedButton.styleFrom(backgroundColor: Colors.deepPurple),
            onPressed: () async {
              await _online.saveApiKey(keyCtrl.text.trim());
              if (ctx.mounted) Navigator.pop(ctx);
            },
            child: const Text('Save'),
          ),
        ],
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black,
      appBar: AppBar(
        backgroundColor: Colors.black,
        title: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text('AI Assistant', style: TextStyle(fontSize: 16)),
            Text(
              _ai.modeLabel,
              style: const TextStyle(fontSize: 11, color: Colors.white38),
            ),
          ],
        ),
        actions: [
          IconButton(
            icon: const Icon(Icons.settings_outlined, size: 20),
            onPressed: _showSettings,
            tooltip: 'Settings',
          ),
          IconButton(
            icon: const Icon(Icons.delete_outline, size: 20),
            onPressed: _clearChat,
            tooltip: 'Clear chat',
          ),
        ],
      ),
      body: Column(
        children: [
          // Mode banner
          Container(
            width: double.infinity,
            padding: const EdgeInsets.symmetric(vertical: 6, horizontal: 16),
            color: Colors.grey[900],
            child: Row(
              children: [
                Container(
                  width: 8,
                  height: 8,
                  decoration: BoxDecoration(
                    shape: BoxShape.circle,
                    color: _ai.currentMode == AIMode.online
                        ? Colors.greenAccent
                        : _ai.currentMode == AIMode.offline
                            ? Colors.amberAccent
                            : Colors.redAccent,
                  ),
                ),
                const SizedBox(width: 8),
                Text(
                  _ai.modeLabel,
                  style: const TextStyle(color: Colors.white54, fontSize: 12),
                ),
              ],
            ),
          ),

          // Messages
          Expanded(
            child: ListView.builder(
              controller: _scrollController,
              padding: const EdgeInsets.all(12),
              itemCount: _messages.length + (_isLoading ? 1 : 0),
              itemBuilder: (_, i) {
                if (i == _messages.length) {
                  return const _TypingIndicator();
                }
                final msg = _messages[i];
                return _MessageBubble(message: msg);
              },
            ),
          ),

          // Quick suggestion chips
          if (_messages.length <= 1)
            SizedBox(
              height: 44,
              child: ListView(
                scrollDirection: Axis.horizontal,
                padding: const EdgeInsets.symmetric(horizontal: 12),
                children: [
                  "What tasks are due soon?",
                  "Summarise my finances",
                  "Whose birthday is coming?",
                  "What notes do I have?",
                ].map((q) => Padding(
                  padding: const EdgeInsets.only(right: 8),
                  child: ActionChip(
                    label: Text(q, style: const TextStyle(fontSize: 12, color: Colors.white70)),
                    backgroundColor: Colors.grey[850],
                    side: BorderSide(color: Colors.deepPurple.shade700),
                    onPressed: () {
                      _inputController.text = q;
                      _sendMessage();
                    },
                  ),
                )).toList(),
              ),
            ),

          // Input bar
          Container(
            color: Colors.grey[900],
            padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 8),
            child: Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: _inputController,
                    style: const TextStyle(color: Colors.white),
                    maxLines: null,
                    textInputAction: TextInputAction.send,
                    onSubmitted: (_) => _sendMessage(),
                    decoration: InputDecoration(
                      hintText: 'Ask me anything...',
                      hintStyle: const TextStyle(color: Colors.white30),
                      filled: true,
                      fillColor: Colors.grey[850],
                      border: OutlineInputBorder(
                        borderRadius: BorderRadius.circular(24),
                        borderSide: BorderSide.none,
                      ),
                      contentPadding: const EdgeInsets.symmetric(horizontal: 16, vertical: 12),
                    ),
                  ),
                ),
                const SizedBox(width: 8),
                GestureDetector(
                  onTap: _sendMessage,
                  child: Container(
                    width: 44,
                    height: 44,
                    decoration: const BoxDecoration(
                      color: Colors.deepPurple,
                      shape: BoxShape.circle,
                    ),
                    child: const Icon(Icons.send, color: Colors.white, size: 20),
                  ),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}

class _MessageBubble extends StatelessWidget {
  const _MessageBubble({required this.message});
  final ChatMessage message;

  @override
  Widget build(BuildContext context) {
    final isUser = message.role == MessageRole.user;

    return Align(
      alignment: isUser ? Alignment.centerRight : Alignment.centerLeft,
      child: Container(
        margin: const EdgeInsets.only(bottom: 10),
        constraints: BoxConstraints(maxWidth: MediaQuery.of(context).size.width * 0.8),
        padding: const EdgeInsets.symmetric(horizontal: 14, vertical: 10),
        decoration: BoxDecoration(
          color: isUser ? Colors.deepPurple[700] : Colors.grey[850],
          borderRadius: BorderRadius.only(
            topLeft: const Radius.circular(16),
            topRight: const Radius.circular(16),
            bottomLeft: Radius.circular(isUser ? 16 : 4),
            bottomRight: Radius.circular(isUser ? 4 : 16),
          ),
        ),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(
              message.content,
              style: TextStyle(
                color: isUser ? Colors.white : Colors.white87,
                fontSize: 14,
                height: 1.5,
              ),
            ),
            if (!isUser) ...[
              const SizedBox(height: 4),
              Text(
                message.isOffline ? '📱 Gemma (offline)' : '🌐 Gemini',
                style: const TextStyle(color: Colors.white30, fontSize: 10),
              ),
            ],
          ],
        ),
      ),
    );
  }
}

class _TypingIndicator extends StatefulWidget {
  const _TypingIndicator();

  @override
  State<_TypingIndicator> createState() => _TypingIndicatorState();
}

class _TypingIndicatorState extends State<_TypingIndicator>
    with SingleTickerProviderStateMixin {
  late AnimationController _controller;
  late Animation<double> _animation;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 1000),
    )..repeat(reverse: true);
    _animation = Tween(begin: 0.3, end: 1.0).animate(_controller);
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Align(
      alignment: Alignment.centerLeft,
      child: Container(
        margin: const EdgeInsets.only(bottom: 10),
        padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 12),
        decoration: BoxDecoration(
          color: Colors.grey[850],
          borderRadius: const BorderRadius.only(
            topLeft: Radius.circular(16),
            topRight: Radius.circular(16),
            bottomRight: Radius.circular(16),
            bottomLeft: Radius.circular(4),
          ),
        ),
        child: FadeTransition(
          opacity: _animation,
          child: const Row(
            mainAxisSize: MainAxisSize.min,
            children: [
              _Dot(delay: 0),
              SizedBox(width: 4),
              _Dot(delay: 150),
              SizedBox(width: 4),
              _Dot(delay: 300),
            ],
          ),
        ),
      ),
    );
  }
}

class _Dot extends StatelessWidget {
  const _Dot({required this.delay});
  final int delay;

  @override
  Widget build(BuildContext context) {
    return Container(
      width: 8,
      height: 8,
      decoration: const BoxDecoration(
        color: Colors.deepPurpleAccent,
        shape: BoxShape.circle,
      ),
    );
  }
}
```

---

## 11. Updated `screens/home_screen.dart`

```dart
import 'package:flutter/material.dart';
import 'tasks_screen.dart';
import 'notes_screen.dart';
import 'finance_screen.dart';
import 'birthdays_screen.dart';
import 'assistant_screen.dart';

class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  int currentIndex = 0;

  final screens = const [
    TasksScreen(),
    NotesScreen(),
    FinanceScreen(),
    BirthdaysScreen(),
    AssistantScreen(),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Life Manager'),
        backgroundColor: Colors.black,
        elevation: 0,
      ),
      body: IndexedStack(
        // IndexedStack keeps all screens alive (preserves scroll state)
        index: currentIndex,
        children: screens,
      ),
      bottomNavigationBar: NavigationBar(
        backgroundColor: Colors.grey[900],
        indicatorColor: Colors.deepPurple,
        selectedIndex: currentIndex,
        onDestinationSelected: (index) => setState(() => currentIndex = index),
        destinations: const [
          NavigationDestination(
            icon: Icon(Icons.check_circle_outline),
            selectedIcon: Icon(Icons.check_circle),
            label: 'Tasks',
          ),
          NavigationDestination(
            icon: Icon(Icons.note_outlined),
            selectedIcon: Icon(Icons.note),
            label: 'Notes',
          ),
          NavigationDestination(
            icon: Icon(Icons.account_balance_wallet_outlined),
            selectedIcon: Icon(Icons.account_balance_wallet),
            label: 'Money',
          ),
          NavigationDestination(
            icon: Icon(Icons.cake_outlined),
            selectedIcon: Icon(Icons.cake),
            label: 'Birthdays',
          ),
          NavigationDestination(
            icon: Icon(Icons.smart_toy_outlined),
            selectedIcon: Icon(Icons.smart_toy),
            label: 'AI',
          ),
        ],
      ),
    );
  }
}
```

---

## 12. Updated `main.dart`

```dart
import 'package:flutter/material.dart';
import 'core/theme.dart';
import 'screens/home_screen.dart';
import 'services/notification_service.dart';
import 'services/connectivity_service.dart';
import 'services/ai_service.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Init services before app launches
  await NotificationService().init();
  await ConnectivityService().init();
  await AIService().initLocalAI(); // loads Gemma model if downloaded

  runApp(const LifeManagerApp());
}

class LifeManagerApp extends StatelessWidget {
  const LifeManagerApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Life Manager',
      theme: AppTheme.darkTheme,
      debugShowCheckedModeBanner: false,
      home: const HomeScreen(),
    );
  }
}
```

---

## 13. Updated `core/theme.dart`

```dart
import 'package:flutter/material.dart';

class AppTheme {
  static final darkTheme = ThemeData(
    brightness: Brightness.dark,
    colorScheme: ColorScheme.dark(
      primary: Colors.deepPurple,
      secondary: Colors.deepPurpleAccent,
      surface: Colors.grey.shade900,
    ),
    scaffoldBackgroundColor: Colors.black,
    appBarTheme: const AppBarTheme(
      backgroundColor: Colors.black,
      elevation: 0,
      foregroundColor: Colors.white,
    ),
    navigationBarTheme: NavigationBarThemeData(
      backgroundColor: Colors.grey[900],
      indicatorColor: Colors.deepPurple,
      labelTextStyle: WidgetStateProperty.all(
        const TextStyle(color: Colors.white70, fontSize: 11),
      ),
    ),
    cardTheme: CardTheme(
      color: Colors.grey[900],
      elevation: 0,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
    ),
    inputDecorationTheme: InputDecorationTheme(
      filled: true,
      fillColor: Colors.grey[850],
      labelStyle: const TextStyle(color: Colors.white54),
      hintStyle: const TextStyle(color: Colors.white30),
      border: OutlineInputBorder(
        borderRadius: BorderRadius.circular(8),
        borderSide: BorderSide.none,
      ),
    ),
    dialogTheme: DialogTheme(
      backgroundColor: Colors.grey[900],
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(16)),
    ),
  );
}
```

---

## SETUP GUIDE

### Step 1 — Run pub get
```bash
flutter pub get
```

### Step 2 — Android permissions
Add to `android/app/src/main/AndroidManifest.xml` inside `<manifest>`:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
```

### Step 3 — Get your Gemini API key (online mode)
1. Go to **aistudio.google.com**
2. Click "Get API Key" → Create key
3. In the app → AI tab → Settings icon → paste the key
4. Free tier: 60 requests/min, more than enough for personal use

### Step 4 — Set up offline AI (optional but recommended)
1. In the app → AI tab → Settings → "Manage Offline Model"
2. First accept Google's Gemma licence at:
   `huggingface.co/google/gemma-2b-it-gpu-int4`
3. Tap **Download Model** — this is a one-time 1.5 GB download
4. Once done, the AI works with no internet connection

---

## HOW THE AI SWITCHING WORKS

```
App starts
    │
    ├── Has internet? ──YES──► Use Gemini 1.5 Flash (fast, powerful)
    │
    └── No internet?  ──────► Gemma model downloaded?
                                    │
                                    ├── YES ──► Use Gemma 2B on-device
                                    │
                                    └── NO  ──► Show "AI unavailable" message
```

The AI always receives your full task list, notes, finance summary, and birthday data as context — so it gives personal, relevant answers.

---

## COMPLETE FILE CHECKLIST

| File | Action |
|---|---|
| `pubspec.yaml` | ✅ Updated |
| `main.dart` | ✅ Updated |
| `core/constants.dart` | ✅ Updated |
| `core/theme.dart` | ✅ Updated |
| `models/chat_message.dart` | ✅ New |
| `services/connectivity_service.dart` | ✅ New |
| `services/app_context_service.dart` | ✅ New |
| `services/ai_service.dart` | ✅ New |
| `services/local_ai_service.dart` | ✅ New |
| `services/online_ai_service.dart` | ✅ New |
| `screens/assistant_screen.dart` | ✅ New |
| `screens/model_download_screen.dart` | ✅ New |
| `screens/home_screen.dart` | ✅ Updated (5th tab) |
| All other screens/models/services | ✅ From previous document |
