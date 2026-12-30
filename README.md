[kurs_y_netim_paneli_prototipi.html](https://github.com/user-attachments/files/37008139/kurs_y_netim_paneli_prototipi.html)
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>EtütPro — Kurs & Etüt Merkezi Yönetim Paneli</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              50: '#eef2ff',
              100: '#e0e7ff',
              500: '#6366f1',
              600: '#4f46e5',
              700: '#4338ca',
            }
          }
        }
      }
    }
  </script>
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #f8fafc;
      color: #0f172a;
      -webkit-tap-highlight-color: transparent;
    }
    /* Custom scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
    .safe-pb {
      padding-bottom: calc(4.5rem + env(safe-area-inset-bottom));
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 antialiased min-h-screen flex flex-col lg:flex-row">

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- DESKTOP SIDEBAR -->
  <aside class="hidden lg:flex lg:flex-col lg:w-64 lg:fixed lg:inset-y-0 bg-white border-r border-slate-200 z-30">
    <!-- Logo & Kurum Adı -->
    <div class="h-16 flex items-center gap-3 px-6 border-b border-slate-100">
      <div class="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center shadow-sm shadow-indigo-200 shrink-0">
        <i data-lucide="graduation-cap" class="w-5 h-5"></i>
      </div>
      <div class="min-w-0">
        <h1 class="text-sm font-bold text-slate-900 truncate" id="sidebar-inst-name">BilgiKöprüsü Etüt</h1>
        <p class="text-[11px] font-medium text-emerald-600 flex items-center gap-1">
          <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span> Aktif Dönem 2026-27
        </p>
      </div>
    </div>

    <!-- Navigation Links -->
    <nav class="flex-1 px-3 py-4 space-y-1 overflow-y-auto" id="desktop-nav">
      <!-- Populated by JS -->
    </nav>

    <!-- User Profile Footer -->
    <div class="p-4 border-t border-slate-100">
      <div class="flex items-center gap-3 p-2.5 rounded-xl bg-slate-50 border border-slate-100">
        <div class="w-9 h-9 rounded-full bg-indigo-100 text-indigo-700 font-bold text-sm flex items-center justify-center shrink-0">
          MY
        </div>
        <div class="min-w-0 flex-1">
          <p class="text-xs font-semibold text-slate-900 truncate">Murat Yıldırım</p>
          <p class="text-[11px] text-slate-500 truncate">Kurum Müdürü</p>
        </div>
      </div>
    </div>
  </aside>

  <!-- MOBILE TOP HEADER -->
  <header class="lg:hidden sticky top-0 z-30 bg-white/95 backdrop-blur border-b border-slate-200 px-4 h-14 flex items-center justify-between">
    <div class="flex items-center gap-2.5 min-w-0">
      <div class="w-8 h-8 rounded-lg bg-indigo-600 text-white flex items-center justify-center shrink-0">
        <i data-lucide="graduation-cap" class="w-4 h-4"></i>
      </div>
      <span class="font-bold text-sm text-slate-900 truncate" id="mobile-inst-name">BilgiKöprüsü Etüt</span>
    </div>
    <button onclick="openNewStudentModal()" class="p-2 rounded-lg bg-indigo-50 text-indigo-600 hover:bg-indigo-100 active:scale-95 transition flex items-center gap-1 text-xs font-semibold">
      <i data-lucide="user-plus" class="w-4 h-4"></i>
      <span>Öğrenci</span>
    </button>
  </header>

  <!-- MAIN CONTENT AREA -->
  <main class="flex-1 lg:pl-64 min-h-screen safe-pb lg:pb-10">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-5 sm:py-7">
      <!-- Dynamic View Container -->
      <div id="view-container"></div>
    </div>
  </main>

  <!-- MOBILE BOTTOM NAVIGATION BAR -->
  <nav class="lg:hidden fixed bottom-0 inset-x-0 bg-white border-t border-slate-200 z-30 px-2 py-1.5 shadow-[0_-4px_12px_rgba(15,23,42,0.05)]" id="mobile-nav">
    <!-- Populated by JS -->
  </nav>

  <!-- MODAL: Yeni Öğrenci Ekle -->
  <div id="modal-new-student" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/50 backdrop-blur-xs">
    <div class="bg-white rounded-2xl shadow-xl border border-slate-200 w-full max-w-md overflow-hidden animate-in fade-in zoom-in-95 duration-150">
      <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="w-8 h-8 rounded-lg bg-indigo-50 text-indigo-600 flex items-center justify-center">
            <i data-lucide="user-plus" class="w-4 h-4"></i>
          </div>
          <h3 class="font-bold text-slate-900 text-base">Yeni Öğrenci Kaydı</h3>
        </div>
        <button onclick="closeModal('modal-new-student')" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 hover:text-slate-600">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <form onsubmit="handleAddStudent(event)" class="p-5 space-y-4">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Öğrenci Adı Soyadı *</label>
          <input type="text" id="new-student-name" required placeholder="Örn: Zeynep Kaya" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Sınıf / Grup *</label>
          <select id="new-student-class" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500">
          </select>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Veli Adı Soyadı *</label>
            <input type="text" id="new-student-parent" required placeholder="Örn: Ayşe Kaya" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Veli Telefonu *</label>
            <input type="tel" id="new-student-phone" required placeholder="0532 000 00 00" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500" />
          </div>
        </div>
        <div class="pt-2 flex items-center justify-end gap-2">
          <button type="button" onclick="closeModal('modal-new-student')" class="px-4 py-2.5 rounded-xl text-sm font-medium text-slate-600 hover:bg-slate-100">İptal</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-semibold bg-indigo-600 text-white hover:bg-indigo-700 shadow-sm shadow-indigo-200">Kaydet</button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: Yoklama Özeti ve WhatsApp Bildirimleri -->
  <div id="modal-attendance-summary" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/50 backdrop-blur-xs">
    <div class="bg-white rounded-2xl shadow-xl border border-slate-200 w-full max-w-lg overflow-hidden">
      <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between bg-emerald-50/60">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center">
            <i data-lucide="check-circle-2" class="w-5 h-5"></i>
          </div>
          <div>
            <h3 class="font-bold text-slate-900 text-base">Yoklama Kaydedildi</h3>
            <p class="text-xs text-emerald-700 font-medium" id="summary-subtitle">8-A LGS • Bugün</p>
          </div>
        </div>
        <button onclick="closeModal('modal-attendance-summary')" class="p-1.5 rounded-lg text-slate-400 hover:bg-white hover:text-slate-600">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <div class="p-5" id="attendance-summary-body">
        <!-- Populated by JS -->
      </div>
      <div class="px-5 py-3.5 bg-slate-50 border-t border-slate-100 flex items-center justify-between">
        <button onclick="closeModal('modal-attendance-summary'); navigate('dashboard')" class="text-sm font-semibold text-indigo-600 hover:text-indigo-700 flex items-center gap-1">
          <span>Ana Sayfaya Dön</span>
          <i data-lucide="arrow-right" class="w-4 h-4"></i>
        </button>
        <button onclick="closeModal('modal-attendance-summary')" class="px-4 py-2 rounded-xl text-sm font-semibold bg-slate-900 text-white hover:bg-slate-800">
          Kapat
        </button>
      </div>
    </div>
  </div>

  <!-- MODAL: Kısa Yoklama Notu Ekle -->
  <div id="modal-note" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/50 backdrop-blur-xs">
    <div class="bg-white rounded-2xl shadow-xl border border-slate-200 w-full max-w-sm overflow-hidden">
      <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
        <h3 class="font-bold text-slate-900 text-sm" id="note-modal-title">Yoklama Notu</h3>
        <button onclick="closeModal('modal-note')" class="p-1 rounded-lg text-slate-400 hover:bg-slate-100">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>
      <div class="p-5 space-y-3">
        <input type="text" id="note-input" placeholder="Örn: 15 dk geç geldi, raporlu vb." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500" />
        <div class="flex flex-wrap gap-1.5">
          <button type="button" onclick="setQuickNote('15 dk geç geldi')" class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-600 text-xs font-medium hover:bg-slate-200">15 dk geç geldi</button>
          <button type="button" onclick="setQuickNote('Veli bilgi verdi')" class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-600 text-xs font-medium hover:bg-slate-200">Veli bilgi verdi</button>
          <button type="button" onclick="setQuickNote('Sağlık raporu')" class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-600 text-xs font-medium hover:bg-slate-200">Sağlık raporu</button>
        </div>
        <div class="pt-2 flex justify-end gap-2">
          <button onclick="closeModal('modal-note')" class="px-3.5 py-2 rounded-xl text-xs font-semibold text-slate-600 hover:bg-slate-100">İptal</button>
          <button onclick="saveNote()" class="px-4 py-2 rounded-xl text-xs font-semibold bg-indigo-600 text-white hover:bg-indigo-700">Notu Kaydet</button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL: Deneme Sonucu Gir -->
  <div id="modal-new-exam" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/50 backdrop-blur-xs">
    <div class="bg-white rounded-2xl shadow-xl border border-slate-200 w-full max-w-md overflow-hidden">
      <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="w-8 h-8 rounded-lg bg-indigo-50 text-indigo-600 flex items-center justify-center">
            <i data-lucide="file-bar-chart-2" class="w-4 h-4"></i>
          </div>
          <h3 class="font-bold text-slate-900 text-base">Deneme Sonucu Ekle</h3>
        </div>
        <button onclick="closeModal('modal-new-exam')" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <form onsubmit="handleAddExam(event)" class="p-5 space-y-4">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Öğrenci *</label>
          <select id="exam-student-select" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500"></select>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Deneme Adı *</label>
          <input type="text" id="exam-name-input" required placeholder="Örn: Özdebir LGS-4" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500" />
        </div>
        <div class="grid grid-cols-3 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Matematik</label>
            <input type="number" step="0.25" min="0" max="40" id="exam-mat" required value="15.5" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Türkçe</label>
            <input type="number" step="0.25" min="0" max="40" id="exam-tur" required value="17.25" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Fen/Sos</label>
            <input type="number" step="0.25" min="0" max="40" id="exam-fen" required value="16" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm" />
          </div>
        </div>
        <div class="pt-2 flex justify-end gap-2">
          <button type="button" onclick="closeModal('modal-new-exam')" class="px-4 py-2.5 rounded-xl text-sm font-medium text-slate-600 hover:bg-slate-100">İptal</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-semibold bg-indigo-600 text-white hover:bg-indigo-700">Kaydet</button>
        </div>
      </form>
    </div>
  </div>

  <!-- APPLICATION SCRIPT -->
  <script>
    // =========================================================================
    // STATE MANAGEMENT (Gerçekçi Türk Öğrenci / Veli Verileri)
    // =========================================================================
    const todayStr = new Date().toISOString().split('T')[0];

    const state = {
      activeView: 'dashboard', // dashboard, attendance, students, payments, exams, settings
      settings: {
        institutionName: 'BilgiKöprüsü Etüt',
        waAttendanceTemplate: 'Sayın [Veli Adı], öğrencimiz [Öğrenci Adı] bugün [Sınıf] dersine katılmamıştır. Bilgilerinize sunarız. — [Kurum Adı]',
        waPaymentTemplate: 'Sayın [Veli Adı], öğrencimiz [Öğrenci Adı] için [Tutar] tutarındaki taksit ödemesinin vadesi ([Vade]) gelmiştir. Bilgi için bize ulaşabilirsiniz. — [Kurum Adı]'
      },
      classes: [
        { id: '8A', name: '8-A LGS', teacher: 'Selin Aksoy', schedule: '09:00 - 12:30', attendanceTaken: true },
        { id: '8B', name: '8-B LGS', teacher: 'Emre Demirtaş', schedule: '09:00 - 12:30', attendanceTaken: true },
        { id: '12A', name: '12-A YKS Sayısal', teacher: 'Hakan Karaca', schedule: '13:30 - 17:00', attendanceTaken: false },
        { id: '12B', name: '12-B YKS EA', teacher: 'Derya Şahin', schedule: '13:30 - 17:00', attendanceTaken: false },
        { id: '7A', name: '7-A Ortaokul', teacher: 'Burak Yılmaz', schedule: '10:00 - 13:00', attendanceTaken: true },
        { id: '11A', name: '11-A YKS Hazırlık', teacher: 'Elif Çelik', schedule: '14:00 - 17:30', attendanceTaken: true },
      ],
      students: [
        // 8-A LGS
        { id: 1, name: 'Kerem Arslan', classId: '8A', parentName: 'Ahmet Arslan', phone: '905324112233' },
        { id: 2, name: 'Zeynep Yılmaz', classId: '8A', parentName: 'Fatma Yılmaz', phone: '905335223344' },
        { id: 3, name: 'Efe Kaya', classId: '8A', parentName: 'Mehmet Kaya', phone: '905426334455' },
        { id: 4, name: 'Elif Demir', classId: '8A', parentName: 'Ayşe Demir', phone: '905357445566' },
        { id: 5, name: 'Mert Çelik', classId: '8A', parentName: 'Hasan Çelik', phone: '905368556677' },
        // 8-B LGS
        { id: 6, name: 'Defne Şahin', classId: '8B', parentName: 'Seda Şahin', phone: '905321119988' },
        { id: 7, name: 'Yusuf Yıldız', classId: '8B', parentName: 'Ali Yıldız', phone: '905432228877' },
        { id: 8, name: 'Nisa Aydın', classId: '8B', parentName: 'Zehra Aydın', phone: '905343337766' },
        { id: 9, name: 'Arda Özdemir', classId: '8B', parentName: 'Mustafa Özdemir', phone: '905354446655' },
        // 12-A YKS Sayısal
        { id: 10, name: 'Emirhan Koç', classId: '12A', parentName: 'İbrahim Koç', phone: '905329991122' },
        { id: 11, name: 'İrem Aktaş', classId: '12A', parentName: 'Meral Aktaş', phone: '905338882233' },
        { id: 12, name: 'Batuhan Öztürk', classId: '12A', parentName: 'Cem Öztürk', phone: '905427773344' },
        { id: 13, name: 'Selin Kılıç', classId: '12A', parentName: 'Aylin Kılıç', phone: '905356664455' },
        { id: 14, name: 'Kaan Doğan', classId: '12A', parentName: 'Serdar Doğan', phone: '905365555566' },
        // 12-B YKS EA
        { id: 15, name: 'Melisa Güneş', classId: '12B', parentName: 'Gül Güneş', phone: '905324441234' },
        { id: 16, name: 'Oğuzhan Erdoğan', classId: '12B', parentName: 'Kemal Erdoğan', phone: '905433332345' },
        { id: 17, name: 'Buse Kurt', classId: '12B', parentName: 'Sevgi Kurt', phone: '905342223456' },
        // 7-A & 11-A
        { id: 18, name: 'Miraç Polat', classId: '7A', parentName: 'Yasin Polat', phone: '905321234567' },
        { id: 19, name: 'Azra Tekin', classId: '7A', parentName: 'Hülya Tekin', phone: '905332345678' },
        { id: 20, name: 'Umut Yalçın', classId: '11A', parentName: 'Ömer Yalçın', phone: '905423456789' },
        { id: 21, name: 'Ecrin Bulut', classId: '11A', parentName: 'Dilek Bulut', phone: '905354567890' },
      ],
      // Bugün bildirim bekleyen devamsızlar
      absencesToday: [
        { studentId: 3, classId: '8A', note: '', notified: false },
        { studentId: 7, classId: '8B', note: 'Veliye ulaşılamadı', notified: false },
        { studentId: 19, classId: '7A', note: '', notified: false },
      ],
      yesterdayAbsenceCount: 5,
      // Ödemeler / Taksitler
      payments: [
        { id: 101, studentId: 3, amount: 3500, dueDate: '2026-12-20', status: 'overdue' },
        { id: 102, studentId: 7, amount: 3200, dueDate: '2026-12-22', status: 'overdue' },
        { id: 103, studentId: 12, amount: 4200, dueDate: '2026-12-25', status: 'overdue' },
        { id: 104, studentId: 16, amount: 4000, dueDate: '2026-12-27', status: 'overdue' },
        { id: 105, studentId: 1, amount: 3500, dueDate: '2027-01-01', status: 'upcoming' },
        { id: 106, studentId: 10, amount: 4200, dueDate: '2027-01-02', status: 'upcoming' },
        { id: 107, studentId: 15, amount: 4000, dueDate: '2027-01-03', status: 'upcoming' },
      ],
      monthlyCollectedBase: 142000,
      monthlyTarget: 180000,
      // Deneme Sınavları
      exams: [
        { id: 1, studentId: 1, examName: 'Özdebir LGS-3', mat: 18.5, tur: 19.0, fen: 17.5, date: '2026-12-18' },
        { id: 2, studentId: 2, examName: 'Özdebir LGS-3', mat: 16.0, tur: 18.25, fen: 18.0, date: '2026-12-18' },
        { id: 3, studentId: 6, examName: 'Özdebir LGS-3', mat: 17.75, tur: 16.5, fen: 19.0, date: '2026-12-18' },
        { id: 4, studentId: 10, examName: 'Töder TYT-2', mat: 32.5, tur: 34.0, fen: 16.5, date: '2026-12-21' },
        { id: 5, studentId: 11, examName: 'Töder TYT-2', mat: 29.0, tur: 35.25, fen: 15.0, date: '2026-12-21' },
        { id: 6, studentId: 15, examName: 'Töder TYT-2', mat: 22.5, tur: 36.0, fen: 17.0, date: '2026-12-21' },
      ],
      // Yoklama Ekranı Geçici State
      attendanceDraft: {
        selectedClassId: '12A',
        date: todayStr,
        records: {} // studentId -> { status: 'present'|'absent'|'late'|'excused', note: '' }
      },
      // Öğrenciler Ekranı Filtreleri
      studentSearch: '',
      studentClassFilter: 'ALL',
      // Not modal geçici
      editingNoteStudentId: null
    };

    const STATUS_CYCLE = ['present', 'absent', 'late', 'excused'];
    const STATUS_META = {
      present: { label: 'Geldi', bg: 'bg-emerald-50 border-emerald-200', badge: 'bg-emerald-500 text-white', text: 'text-emerald-700', dot: 'bg-emerald-500' },
      absent:  { label: 'Gelmedi', bg: 'bg-rose-50 border-rose-200', badge: 'bg-rose-500 text-white', text: 'text-rose-700', dot: 'bg-rose-500' },
      late:    { label: 'Geç Kaldı', bg: 'bg-amber-50 border-amber-200', badge: 'bg-amber-500 text-white', text: 'text-amber-700', dot: 'bg-amber-500' },
      excused: { label: 'İzinli', bg: 'bg-sky-50 border-sky-200', badge: 'bg-sky-500 text-white', text: 'text-sky-700', dot: 'bg-sky-500' },
    };

    const NAV_ITEMS = [
      { id: 'dashboard', label: 'Ana Sayfa', shortLabel: 'Özet', icon: 'layout-dashboard' },
      { id: 'attendance', label: 'Yoklama', shortLabel: 'Yoklama', icon: 'clipboard-check' },
      { id: 'students', label: 'Öğrenciler', shortLabel: 'Öğrenci', icon: 'users' },
      { id: 'payments', label: 'Ödemeler / Taksitler', shortLabel: 'Ödeme', icon: 'wallet' },
      { id: 'exams', label: 'Deneme Sınavları', shortLabel: 'Deneme', icon: 'file-bar-chart-2' },
      { id: 'settings', label: 'Ayarlar', shortLabel: 'Ayarlar', icon: 'settings' },
    ];

    // =========================================================================
    // HELPERS
    // =========================================================================
    function formatCurrency(val) {
      return new Intl.NumberFormat('tr-TR').format(val) + ' ₺';
    }

    function getStudentById(id) {
      return state.students.find(s => s.id === Number(id));
    }

    function getClassById(id) {
      return state.classes.find(c => c.id === id);
    }

    function buildWhatsAppUrl(phone, message) {
      const cleanPhone = String(phone).replace(/\D/g, '');
      return `https://wa.me/${cleanPhone}?text=${encodeURIComponent(message)}`;
    }

    function getAttendanceMessage(student, cls) {
      return state.settings.waAttendanceTemplate
        .replace('[Veli Adı]', student.parentName)
        .replace('[Öğrenci Adı]', student.name)
        .replace('[Sınıf]', cls ? cls.name : '')
        .replace('[Kurum Adı]', state.settings.institutionName);
    }

    function getPaymentMessage(student, payment) {
      return state.settings.waPaymentTemplate
        .replace('[Veli Adı]', student.parentName)
        .replace('[Öğrenci Adı]', student.name)
        .replace('[Tutar]', formatCurrency(payment.amount))
        .replace('[Vade]', payment.dueDate)
        .replace('[Kurum Adı]', state.settings.institutionName);
    }

    function showToast(text, type = 'success') {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      const colors = type === 'success'
        ? 'bg-emerald-600 text-white'
        : type === 'warning'
        ? 'bg-amber-600 text-white'
        : 'bg-slate-900 text-white';
      el.className = `${colors} px-4 py-2.5 rounded-xl shadow-lg text-xs sm:text-sm font-semibold flex items-center gap-2 pointer-events-auto transition-all duration-300`;
      el.innerHTML = `<i data-lucide="${type === 'success' ? 'check-circle-2' : 'info'}" class="w-4 h-4 shrink-0"></i><span>${text}</span>`;
      container.appendChild(el);
      lucide.createIcons();
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transform = 'translateY(-8px)';
        setTimeout(() => el.remove(), 300);
      }, 2800);
    }

    function openModal(id) {
      document.getElementById(id).classList.remove('hidden');
      lucide.createIcons();
    }

    function closeModal(id) {
      document.getElementById(id).classList.add('hidden');
    }

    // =========================================================================
    // NAVIGATION & RENDERING
    // =========================================================================
    function renderNav() {
      // Desktop Sidebar
      const desktopNav = document.getElementById('desktop-nav');
      desktopNav.innerHTML = NAV_ITEMS.map(item => {
        const active = state.activeView === item.id;
        return `
          <button onclick="navigate('${item.id}')"
            class="w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition-all ${
              active
                ? 'bg-indigo-50 text-indigo-700 font-semibold shadow-2xs'
                : 'text-slate-600 hover:bg-slate-100 hover:text-slate-900'
            }">
            <i data-lucide="${item.icon}" class="w-4.5 h-4.5 ${active ? 'text-indigo-600' : 'text-slate-400'}"></i>
            <span class="truncate">${item.label}</span>
          </button>
        `;
      }).join('');

      // Mobile Bottom Bar
      const mobileNav = document.getElementById('mobile-nav');
      mobileNav.innerHTML = `<div class="grid grid-cols-6 gap-0.5">` + NAV_ITEMS.map(item => {
        const active = state.activeView === item.id;
        return `
          <button onclick="navigate('${item.id}')"
            class="flex flex-col items-center justify-center py-1.5 rounded-xl transition ${
              active ? 'text-indigo-600 bg-indigo-50/70' : 'text-slate-500 hover:text-slate-800'
            }">
            <i data-lucide="${item.icon}" class="w-5 h-5 mb-0.5"></i>
            <span class="text-[10px] font-semibold leading-none truncate max-w-full">${item.shortLabel}</span>
          </button>
        `;
      }).join('') + `</div>`;

      // Kurum adı güncelle
      document.getElementById('sidebar-inst-name').textContent = state.settings.institutionName;
      document.getElementById('mobile-inst-name').textContent = state.settings.institutionName;
    }

    function navigate(viewId, extra = null) {
      state.activeView = viewId;
      if (viewId === 'attendance') {
        if (extra && extra.classId) {
          state.attendanceDraft.selectedClassId = extra.classId;
        }
        initAttendanceDraft(state.attendanceDraft.selectedClassId);
      }
      render();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function render() {
      renderNav();
      const container = document.getElementById('view-container');
      switch (state.activeView) {
        case 'dashboard': container.innerHTML = renderDashboard(); break;
        case 'attendance': container.innerHTML = renderAttendance(); break;
        case 'students': container.innerHTML = renderStudents(); break;
        case 'payments': container.innerHTML = renderPayments(); break;
        case 'exams': container.innerHTML = renderExams(); break;
        case 'settings': container.innerHTML = renderSettings(); break;
      }
      lucide.createIcons();
    }

    // =========================================================================
    // VIEW 1: ANA SAYFA (DASHBOARD)
    // =========================================================================
    function renderDashboard() {
      const pendingNotifications = state.absencesToday.filter(a => !a.notified);
      const absenceDiff = state.absencesToday.length - state.yesterdayAbsenceCount;
      const absenceDiffLabel = absenceDiff === 0
        ? 'Dünle aynı'
        : absenceDiff > 0
        ? `Düne göre +${absenceDiff}`
        : `Düne göre ${absenceDiff}`;
      const untakenClasses = state.classes.filter(c => !c.attendanceTaken);

      const overduePayments = state.payments.filter(p => p.status === 'overdue');
      const overdueTotal = overduePayments.reduce((sum, p) => sum + p.amount, 0);
      const collectedPct = Math.min(100, Math.round((state.monthlyCollectedBase / state.monthlyTarget) * 100));

      const actionPayments = state.payments
        .filter(p => p.status === 'overdue' || p.status === 'upcoming')
        .slice(0, 5);

      return `
        <!-- Başlık -->
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 mb-6">
          <div>
            <h2 class="text-xl sm:text-2xl font-bold text-slate-900 tracking-tight">Hoş geldiniz, Murat Bey</h2>
            <p class="text-xs sm:text-sm text-slate-500 mt-0.5">Bugünkü yoklama, veli bildirimleri ve tahsilat özeti</p>
          </div>
          <div class="inline-flex items-center gap-2 self-start sm:self-auto px-3 py-1.5 rounded-full bg-white border border-slate-200 text-xs font-medium text-slate-600 shadow-2xs">
            <i data-lucide="calendar" class="w-3.5 h-3.5 text-indigo-500"></i>
            <span>${new Date().toLocaleDateString('tr-TR', { weekday: 'long', day: 'numeric', month: 'long' })}</span>
          </div>
        </div>

        <!-- 4 Tıklanabilir KPI Kartı -->
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4 mb-6">
          <!-- KPI 1: Bugünkü Devamsızlık -->
          <button onclick="navigate('attendance')" class="text-left bg-white p-4 sm:p-5 rounded-2xl border border-slate-200 shadow-2xs hover:border-rose-300 hover:shadow-md transition group">
            <div class="flex items-center justify-between mb-3">
              <span class="text-xs font-semibold text-slate-500">Bugünkü Devamsızlık</span>
              <div class="w-8 h-8 rounded-lg bg-rose-50 text-rose-600 flex items-center justify-center group-hover:scale-105 transition">
                <i data-lucide="user-x" class="w-4 h-4"></i>
              </div>
            </div>
            <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">${state.absencesToday.length}</div>
            <div class="mt-1.5 flex items-center gap-1 text-[11px] font-semibold ${absenceDiff <= 0 ? 'text-emerald-600' : 'text-rose-600'}">
              <i data-lucide="${absenceDiff <= 0 ? 'trending-down' : 'trending-up'}" class="w-3.5 h-3.5"></i>
              <span>${absenceDiffLabel}</span>
            </div>
          </button>

          <!-- KPI 2: Yoklaması Alınmayan Sınıf -->
          <button onclick="navigate('attendance', { classId: '${untakenClasses[0]?.id || '8A'}' })" class="text-left bg-white p-4 sm:p-5 rounded-2xl border border-slate-200 shadow-2xs hover:border-amber-300 hover:shadow-md transition group">
            <div class="flex items-center justify-between mb-3">
              <span class="text-xs font-semibold text-slate-500">Yoklaması Alınmayan</span>
              <div class="w-8 h-8 rounded-lg bg-amber-50 text-amber-600 flex items-center justify-center group-hover:scale-105 transition">
                <i data-lucide="clock" class="w-4 h-4"></i>
              </div>
            </div>
            <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">${untakenClasses.length}<span class="text-lg font-bold text-slate-400">/${state.classes.length}</span></div>
            <div class="mt-1.5 text-[11px] font-medium text-amber-700 truncate">
              ${untakenClasses.length > 0 ? untakenClasses.map(c => c.name).join(', ') : 'Tüm sınıflar tamamlandı!'}
            </div>
          </button>

          <!-- KPI 3: Geciken Taksitler -->
          <button onclick="navigate('payments')" class="text-left bg-white p-4 sm:p-5 rounded-2xl border border-slate-200 shadow-2xs hover:border-indigo-300 hover:shadow-md transition group">
            <div class="flex items-center justify-between mb-3">
              <span class="text-xs font-semibold text-slate-500">Geciken Taksitler</span>
              <div class="w-8 h-8 rounded-lg bg-indigo-50 text-indigo-600 flex items-center justify-center group-hover:scale-105 transition">
                <i data-lucide="alert-circle" class="w-4 h-4"></i>
              </div>
            </div>
            <div class="text-xl sm:text-2xl font-extrabold text-slate-900">${formatCurrency(overdueTotal)}</div>
            <div class="mt-1.5 text-[11px] font-semibold text-rose-600">${overduePayments.length} öğrenci gecikmede</div>
          </button>

          <!-- KPI 4: Bu Ay Tahsilat -->
          <button onclick="navigate('payments')" class="text-left bg-white p-4 sm:p-5 rounded-2xl border border-slate-200 shadow-2xs hover:border-emerald-300 hover:shadow-md transition group">
            <div class="flex items-center justify-between mb-3">
              <span class="text-xs font-semibold text-slate-500">Bu Ay Tahsilat</span>
              <div class="w-8 h-8 rounded-lg bg-emerald-50 text-emerald-600 flex items-center justify-center group-hover:scale-105 transition">
                <i data-lucide="trending-up" class="w-4 h-4"></i>
              </div>
            </div>
            <div class="text-xl sm:text-2xl font-extrabold text-slate-900">${formatCurrency(state.monthlyCollectedBase)}</div>
            <div class="mt-2">
              <div class="flex items-center justify-between text-[11px] font-semibold mb-1">
                <span class="text-emerald-700">%${collectedPct}</span>
                <span class="text-slate-400">Hedef: ${formatCurrency(state.monthlyTarget)}</span>
              </div>
              <div class="w-full h-1.5 bg-slate-100 rounded-full overflow-hidden">
                <div class="h-full bg-emerald-500 rounded-full transition-all duration-500" style="width: ${collectedPct}%"></div>
              </div>
            </div>
          </button>
        </div>

        <!-- Orta Sıra: 2 Aksiyon Listesi -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 sm:gap-6 mb-6">
          <!-- Sol Kutu: Bugün Bildirim Bekleyenler -->
          <section class="bg-white rounded-2xl border border-slate-200 shadow-2xs overflow-hidden flex flex-col">
            <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
              <div class="flex items-center gap-2.5">
                <span class="w-2.5 h-2.5 rounded-full bg-rose-500"></span>
                <h3 class="font-bold text-slate-900 text-sm sm:text-base">Bugün Bildirim Bekleyenler</h3>
              </div>
              <span class="px-2.5 py-0.5 rounded-full text-xs font-bold ${pendingNotifications.length ? 'bg-rose-50 text-rose-700' : 'bg-emerald-50 text-emerald-700'}">
                ${pendingNotifications.length} Kişi
              </span>
            </div>
            <div class="divide-y divide-slate-100 flex-1">
              ${pendingNotifications.length === 0 ? `
                <div class="p-8 text-center">
                  <div class="w-12 h-12 rounded-2xl bg-emerald-50 text-emerald-600 mx-auto mb-3 flex items-center justify-center">
                    <i data-lucide="check-check" class="w-6 h-6"></i>
                  </div>
                  <p class="text-sm font-semibold text-slate-900">Tüm bildirimler gönderildi!</p>
                  <p class="text-xs text-slate-500 mt-1">Bugün için bekleyen veli bildirimi bulunmuyor.</p>
                </div>
              ` : pendingNotifications.map(item => {
                const student = getStudentById(item.studentId);
                const cls = getClassById(item.classId);
                if (!student) return '';
                const waUrl = buildWhatsAppUrl(student.phone, getAttendanceMessage(student, cls));
                return `
                  <div class="px-5 py-3.5 flex items-center justify-between gap-3 hover:bg-slate-50/80 transition">
                    <div class="min-w-0">
                      <p class="text-sm font-semibold text-slate-900 truncate">${student.name}</p>
                      <p class="text-xs text-slate-500 flex items-center gap-1.5 mt-0.5">
                        <span class="px-1.5 py-0.5 rounded bg-slate-100 text-slate-600 font-medium">${cls?.name || ''}</span>
                        <span class="truncate">Veli: ${student.parentName}</span>
                      </p>
                    </div>
                    <a href="${waUrl}" target="_blank" rel="noopener"
                      onclick="markAbsenceNotified(${student.id})"
                      class="shrink-0 inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold shadow-sm shadow-emerald-100 transition active:scale-95">
                      <i data-lucide="message-circle" class="w-3.5 h-3.5"></i>
                      <span>WhatsApp ile Yaz</span>
                    </a>
                  </div>
                `;
              }).join('')}
            </div>
          </section>

          <!-- Sağ Kutu: Yaklaşan & Geciken Ödemeler -->
          <section class="bg-white rounded-2xl border border-slate-200 shadow-2xs overflow-hidden flex flex-col">
            <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
              <div class="flex items-center gap-2.5">
                <span class="w-2.5 h-2.5 rounded-full bg-indigo-500"></span>
                <h3 class="font-bold text-slate-900 text-sm sm:text-base">Yaklaşan & Geciken Ödemeler</h3>
              </div>
              <button onclick="navigate('payments')" class="text-xs font-semibold text-indigo-600 hover:text-indigo-700">Tümünü Gör</button>
            </div>
            <div class="divide-y divide-slate-100 flex-1">
              ${actionPayments.length === 0 ? `
                <div class="p-8 text-center">
                  <p class="text-sm font-semibold text-slate-900">Bekleyen ödeme yok</p>
                </div>
              ` : actionPayments.map(p => {
                const student = getStudentById(p.studentId);
                if (!student) return '';
                const isOverdue = p.status === 'overdue';
                const waUrl = buildWhatsAppUrl(student.phone, getPaymentMessage(student, p));
                return `
                  <div class="px-5 py-3.5 flex items-center justify-between gap-2 hover:bg-slate-50/80 transition">
                    <div class="min-w-0">
                      <div class="flex items-center gap-2">
                        <p class="text-sm font-semibold text-slate-900 truncate">${student.name}</p>
                        <span class="px-1.5 py-0.5 rounded text-[10px] font-bold ${isOverdue ? 'bg-rose-50 text-rose-700' : 'bg-amber-50 text-amber-700'}">
                          ${isOverdue ? 'Gecikti' : 'Yaklaşıyor'}
                        </span>
                      </div>
                      <p class="text-xs text-slate-500 mt-0.5">${formatCurrency(p.amount)} • Vade: ${p.dueDate}</p>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                      <a href="${waUrl}" target="_blank" rel="noopener" title="WhatsApp Hatırlat"
                        class="p-2 rounded-xl border border-slate-200 text-emerald-600 hover:bg-emerald-50 hover:border-emerald-200 transition">
                        <i data-lucide="message-circle" class="w-4 h-4"></i>
                      </a>
                      <button onclick="markPaymentPaid(${p.id})"
                        class="px-2.5 py-2 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold transition active:scale-95">
                        Ödendi
                      </button>
                    </div>
                  </div>
                `;
              }).join('')}
            </div>
          </section>
        </div>

        <!-- Alt Sıra: Hızlı Erişim Çubuğu -->
        <section class="bg-slate-900 rounded-2xl p-4 sm:p-5 text-white flex flex-col sm:flex-row sm:items-center justify-between gap-4 shadow-sm">
          <div>
            <p class="text-xs font-semibold text-indigo-300 uppercase tracking-wider">Hızlı Erişim</p>
            <p class="text-sm font-medium text-slate-200 mt-0.5">En sık kullanılan işlemleri tek tıkla başlatın</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button onclick="openNewStudentModal()" class="inline-flex items-center gap-1.5 px-3.5 py-2.5 rounded-xl bg-white text-slate-900 hover:bg-slate-100 text-xs font-bold transition">
              <i data-lucide="user-plus" class="w-4 h-4 text-indigo-600"></i>
              <span>+ Yeni Öğrenci</span>
            </button>
            <button onclick="navigate('attendance')" class="inline-flex items-center gap-1.5 px-3.5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-bold transition">
              <i data-lucide="clipboard-check" class="w-4 h-4"></i>
              <span>Yoklama Al</span>
            </button>
            <button onclick="openNewExamModal()" class="inline-flex items-center gap-1.5 px-3.5 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-white text-xs font-bold transition">
              <i data-lucide="file-bar-chart-2" class="w-4 h-4 text-emerald-400"></i>
              <span>Deneme Sonucu Gir</span>
            </button>
          </div>
        </section>
      `;
    }

    function markAbsenceNotified(studentId) {
      const target = state.absencesToday.find(a => a.studentId === studentId);
      if (target) {
        target.notified = true;
        showToast('Bildirim gönderildi olarak işaretlendi');
        setTimeout(() => render(), 250);
      }
    }

    function markPaymentPaid(paymentId) {
      const payment = state.payments.find(p => p.id === paymentId);
      if (payment && payment.status !== 'paid') {
        payment.status = 'paid';
        state.monthlyCollectedBase += payment.amount;
        showToast(`${formatCurrency(payment.amount)} tahsilat olarak işlendi`);
        render();
      }
    }

    // =========================================================================
    // VIEW 2: YOKLAMA EKRANI ("10 SANİYE KURALI")
    // =========================================================================
    function initAttendanceDraft(classId) {
      state.attendanceDraft.selectedClassId = classId;
      const studentsInClass = state.students.filter(s => s.classId === classId);
      const records = {};
      studentsInClass.forEach(s => {
        const existingAbsent = state.absencesToday.find(a => a.studentId === s.id);
        records[s.id] = {
          status: existingAbsent ? 'absent' : 'present',
          note: existingAbsent ? existingAbsent.note : ''
        };
      });
      state.attendanceDraft.records = records;
    }

    function selectAttendanceClass(classId) {
      initAttendanceDraft(classId);
      render();
    }

    function cycleStudentStatus(studentId) {
      const rec = state.attendanceDraft.records[studentId];
      if (!rec) return;
      const idx = STATUS_CYCLE.indexOf(rec.status);
      rec.status = STATUS_CYCLE[(idx + 1) % STATUS_CYCLE.length];
      render();
    }

    function openNoteModal(studentId, event) {
      event.stopPropagation();
      state.editingNoteStudentId = studentId;
      const student = getStudentById(studentId);
      const rec = state.attendanceDraft.records[studentId];
      document.getElementById('note-modal-title').textContent = `${student.name} — Not`;
      document.getElementById('note-input').value = rec?.note || '';
      openModal('modal-note');
    }

    function setQuickNote(text) {
      document.getElementById('note-input').value = text;
    }

    function saveNote() {
      const id = state.editingNoteStudentId;
      if (id && state.attendanceDraft.records[id]) {
        state.attendanceDraft.records[id].note = document.getElementById('note-input').value.trim();
      }
      closeModal('modal-note');
      render();
    }

    function saveAttendance() {
      const classId = state.attendanceDraft.selectedClassId;
      const cls = getClassById(classId);
      if (cls) cls.attendanceTaken = true;

      // Bu sınıfa ait eski devamsızlıkları temizle ve yenilerini ekle
      state.absencesToday = state.absencesToday.filter(a => a.classId !== classId);
      const newlyAbsent = [];

      Object.entries(state.attendanceDraft.records).forEach(([studentIdStr, rec]) => {
        const studentId = Number(studentIdStr);
        if (rec.status === 'absent') {
          state.absencesToday.push({ studentId, classId, note: rec.note || '', notified: false });
          newlyAbsent.push({ student: getStudentById(studentId), note: rec.note || '' });
        }
      });

      // Özet modalını doldur
      document.getElementById('summary-subtitle').textContent = `${cls.name} • ${state.attendanceDraft.date}`;
      const body = document.getElementById('attendance-summary-body');

      if (newlyAbsent.length === 0) {
        body.innerHTML = `
          <div class="text-center py-6">
            <div class="w-12 h-12 rounded-2xl bg-emerald-50 text-emerald-600 mx-auto mb-3 flex items-center justify-center">
              <i data-lucide="party-popper" class="w-6 h-6"></i>
            </div>
            <p class="text-sm font-bold text-slate-900">Harika! Tüm sınıf eksiksiz derste.</p>
            <p class="text-xs text-slate-500 mt-1">Veli bildirimi gönderilecek devamsız öğrenci yok.</p>
          </div>
        `;
      } else {
        body.innerHTML = `
          <p class="text-sm text-slate-600 mb-3">
            Gelmeyen <strong class="text-rose-600">${newlyAbsent.length} öğrencinin</strong> velisine şimdi WhatsApp ile bildirim göndermek ister misiniz?
          </p>
          <div class="space-y-2.5 max-h-64 overflow-y-auto pr-1">
            ${newlyAbsent.map(({ student, note }) => {
              const waUrl = buildWhatsAppUrl(student.phone, getAttendanceMessage(student, cls));
              return `
                <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 flex items-center justify-between gap-3">
                  <div class="min-w-0">
                    <p class="text-sm font-semibold text-slate-900 truncate">${student.name}</p>
                    <p class="text-xs text-slate-500 truncate">Veli: ${student.parentName}${note ? ` • ${note}` : ''}</p>
                  </div>
                  <a href="${waUrl}" target="_blank" rel="noopener"
                    onclick="markAbsenceNotified(${student.id})"
                    class="shrink-0 inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition">
                    <i data-lucide="message-circle" class="w-3.5 h-3.5"></i>
                    <span>WhatsApp'ta Aç</span>
                  </a>
                </div>
              `;
            }).join('')}
          </div>
        `;
      }

      openModal('modal-attendance-summary');
      showToast(`${cls.name} yoklaması kaydedildi`);
    }

    function renderAttendance() {
      const selectedClassId = state.attendanceDraft.selectedClassId;
      const studentsInClass = state.students.filter(s => s.classId === selectedClassId);
      const absentCount = Object.values(state.attendanceDraft.records).filter(r => r.status === 'absent').length;
      const lateCount = Object.values(state.attendanceDraft.records).filter(r => r.status === 'late').length;

      return `
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 mb-5">
          <div>
            <h2 class="text-xl sm:text-2xl font-bold text-slate-900 tracking-tight">Hızlı Yoklama</h2>
            <p class="text-xs sm:text-sm text-slate-500 mt-0.5">Satıra dokunarak durumu değiştirin (Varsayılan: Herkes Geldi)</p>
          </div>
          <input type="date" value="${state.attendanceDraft.date}" onchange="state.attendanceDraft.date = this.value"
            class="px-3.5 py-2 rounded-xl bg-white border border-slate-200 text-sm font-medium text-slate-700 shadow-2xs self-start sm:self-auto" />
        </div>

        <!-- Sınıf Seçici Kartlar -->
        <div class="flex gap-2 overflow-x-auto pb-2 mb-4 -mx-1 px-1">
          ${state.classes.map(cls => {
            const active = cls.id === selectedClassId;
            return `
              <button onclick="selectAttendanceClass('${cls.id}')"
                class="shrink-0 px-4 py-2.5 rounded-xl border text-left transition ${
                  active
                    ? 'bg-indigo-600 border-indigo-600 text-white shadow-sm shadow-indigo-200'
                    : 'bg-white border-slate-200 text-slate-700 hover:border-indigo-300'
                }">
                <div class="flex items-center gap-2">
                  <span class="text-xs font-bold">${cls.name}</span>
                  ${cls.attendanceTaken
                    ? `<i data-lucide="check-circle-2" class="w-3.5 h-3.5 ${active ? 'text-emerald-200' : 'text-emerald-500'}"></i>`
                    : `<span class="w-2 h-2 rounded-full bg-amber-400"></span>`
                  }
                </div>
                <p class="text-[10px] mt-0.5 ${active ? 'text-indigo-100' : 'text-slate-400'}">${cls.schedule}</p>
              </button>
            `;
          }).join('')}
        </div>

        <!-- Durum Özeti Şeridi -->
        <div class="flex flex-wrap items-center gap-2 mb-4 text-xs font-semibold">
          <span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-700 border border-emerald-100">Geldi: ${studentsInClass.length - absentCount - lateCount}</span>
          <span class="px-2.5 py-1 rounded-lg bg-rose-50 text-rose-700 border border-rose-100">Gelmedi: ${absentCount}</span>
          <span class="px-2.5 py-1 rounded-lg bg-amber-50 text-amber-700 border border-amber-100">Geç: ${lateCount}</span>
          <span class="text-slate-400 font-normal ml-auto hidden sm:inline">Döngü: Geldi → Gelmedi → Geç → İzinli</span>
        </div>

        <!-- Öğrenci Listesi -->
        <div class="space-y-2.5 mb-28">
          ${studentsInClass.map(s => {
            const rec = state.attendanceDraft.records[s.id] || { status: 'present', note: '' };
            const meta = STATUS_META[rec.status];
            return `
              <div onclick="cycleStudentStatus(${s.id})"
                class="cursor-pointer select-none p-4 rounded-2xl border transition active:scale-[0.99] flex items-center justify-between gap-3 ${meta.bg}">
                <div class="flex items-center gap-3 min-w-0">
                  <div class="w-3 h-3 rounded-full shrink-0 ${meta.dot}"></div>
                  <div class="min-w-0">
                    <p class="text-sm sm:text-base font-bold text-slate-900 truncate">${s.name}</p>
                    <p class="text-xs text-slate-600 truncate">
                      Veli: ${s.parentName}
                      ${rec.note ? `<span class="ml-1.5 px-1.5 py-0.5 rounded bg-white/80 text-slate-700 font-medium border border-slate-200/60">📝 ${rec.note}</span>` : ''}
                    </p>
                  </div>
                </div>
                <div class="flex items-center gap-2 shrink-0">
                  <button type="button" onclick="openNoteModal(${s.id}, event)" title="Not Ekle"
                    class="p-2 rounded-xl bg-white/80 border border-slate-200/70 text-slate-600 hover:text-indigo-600 hover:bg-white transition">
                    <i data-lucide="message-square-plus" class="w-4 h-4"></i>
                  </button>
                  <span class="min-w-[78px] text-center px-3 py-1.5 rounded-xl text-xs font-bold shadow-2xs ${meta.badge}">
                    ${meta.label}
                  </span>
                </div>
              </div>
            `;
          }).join('')}
        </div>

        <!-- Alt Sabit Kaydet Butonu -->
        <div class="fixed bottom-16 lg:bottom-4 inset-x-0 lg:left-64 px-4 z-20 pointer-events-none">
          <div class="max-w-6xl mx-auto flex justify-center sm:justify-end">
            <button onclick="saveAttendance()"
              class="pointer-events-auto w-full sm:w-auto px-6 py-3.5 rounded-2xl bg-slate-900 hover:bg-slate-800 text-white font-bold text-sm shadow-xl shadow-slate-900/20 flex items-center justify-center gap-2 transition active:scale-95">
              <i data-lucide="save" class="w-4 h-4 text-emerald-400"></i>
              <span>Yoklamayı Kaydet (${absentCount} Gelmedi)</span>
            </button>
          </div>
        </div>
      `;
    }

    // =========================================================================
    // VIEW 3: ÖĞRENCİLER
    // =========================================================================
    function renderStudents() {
      const q = state.studentSearch.toLocaleLowerCase('tr-TR');
      const filtered = state.students.filter(s => {
        const matchesClass = state.studentClassFilter === 'ALL' || s.classId === state.studentClassFilter;
        const matchesQuery = s.name.toLocaleLowerCase('tr-TR').includes(q) || s.parentName.toLocaleLowerCase('tr-TR').includes(q);
        return matchesClass && matchesQuery;
      });

      return `
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
          <div>
            <h2 class="text-xl sm:text-2xl font-bold text-slate-900 tracking-tight">Öğrenciler</h2>
            <p class="text-xs sm:text-sm text-slate-500 mt-0.5">Toplam ${state.students.length} kayıtlı öğrenci</p>
          </div>
          <button onclick="openNewStudentModal()" class="inline-flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-sm shadow-indigo-200 transition">
            <i data-lucide="user-plus" class="w-4 h-4"></i>
            <span>Yeni Öğrenci</span>
          </button>
        </div>

        <!-- Arama ve Sınıf Filtresi -->
        <div class="flex flex-col sm:flex-row gap-3 mb-5">
          <div class="relative flex-1">
            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
            <input type="text" value="${state.studentSearch}" oninput="state.studentSearch = this.value; renderStudentsTableOnly()"
              placeholder="Öğrenci veya veli adı ara..."
              class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-white border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500" />
          </div>
          <select onchange="state.studentClassFilter = this.value; render()"
            class="px-4 py-2.5 rounded-xl bg-white border border-slate-200 text-sm font-medium text-slate-700">
            <option value="ALL" ${state.studentClassFilter === 'ALL' ? 'selected' : ''}>Tüm Sınıflar</option>
            ${state.classes.map(c => `<option value="${c.id}" ${state.studentClassFilter === c.id ? 'selected' : ''}>${c.name}</option>`).join('')}
          </select>
        </div>

        <!-- Öğrenci Tablosu -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-2xs overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="bg-slate-50 border-b border-slate-200 text-[11px] font-bold text-slate-500 uppercase tracking-wider">
                  <th class="px-5 py-3.5">Öğrenci</th>
                  <th class="px-5 py-3.5">Sınıf</th>
                  <th class="px-5 py-3.5">Veli</th>
                  <th class="px-5 py-3.5">Telefon</th>
                  <th class="px-5 py-3.5 text-right">İletişim</th>
                </tr>
              </thead>
              <tbody id="students-tbody" class="divide-y divide-slate-100 text-sm">
                ${buildStudentsRows(filtered)}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function buildStudentsRows(list) {
      if (list.length === 0) {
        return `<tr><td colspan="5" class="px-5 py-8 text-center text-slate-500 text-sm">Aramanızla eşleşen öğrenci bulunamadı.</td></tr>`;
      }
      return list.map(s => {
        const cls = getClassById(s.classId);
        const waUrl = buildWhatsAppUrl(s.phone, `Merhaba Sayın ${s.parentName}, ${state.settings.institutionName} olarak iletişime geçiyoruz.`);
        return `
          <tr class="hover:bg-slate-50/80 transition">
            <td class="px-5 py-3.5 font-semibold text-slate-900 whitespace-nowrap">${s.name}</td>
            <td class="px-5 py-3.5 whitespace-nowrap">
              <span class="px-2 py-1 rounded-lg bg-indigo-50 text-indigo-700 text-xs font-semibold">${cls?.name || s.classId}</span>
            </td>
            <td class="px-5 py-3.5 text-slate-600 whitespace-nowrap">${s.parentName}</td>
            <td class="px-5 py-3.5 text-slate-500 text-xs whitespace-nowrap">${s.phone}</td>
            <td class="px-5 py-3.5 text-right whitespace-nowrap">
              <a href="${waUrl}" target="_blank" rel="noopener" class="inline-flex items-center gap-1 px-2.5 py-1.5 rounded-lg bg-emerald-50 text-emerald-700 hover:bg-emerald-100 text-xs font-semibold transition">
                <i data-lucide="message-circle" class="w-3.5 h-3.5"></i>
                <span>Yaz</span>
              </a>
            </td>
          </tr>
        `;
      }).join('');
    }

    function renderStudentsTableOnly() {
      const q = state.studentSearch.toLocaleLowerCase('tr-TR');
      const filtered = state.students.filter(s => {
        const matchesClass = state.studentClassFilter === 'ALL' || s.classId === state.studentClassFilter;
        const matchesQuery = s.name.toLocaleLowerCase('tr-TR').includes(q) || s.parentName.toLocaleLowerCase('tr-TR').includes(q);
        return matchesClass && matchesQuery;
      });
      const tbody = document.getElementById('students-tbody');
      if (tbody) {
        tbody.innerHTML = buildStudentsRows(filtered);
        lucide.createIcons();
      }
    }

    // =========================================================================
    // VIEW 4: ÖDEMELER / TAKSİTLER
    // =========================================================================
    function renderPayments() {
      const overdue = state.payments.filter(p => p.status === 'overdue');
      const upcoming = state.payments.filter(p => p.status === 'upcoming');
      const paid = state.payments.filter(p => p.status === 'paid');

      return `
        <div class="mb-5">
          <h2 class="text-xl sm:text-2xl font-bold text-slate-900 tracking-tight">Ödemeler & Taksitler</h2>
          <p class="text-xs sm:text-sm text-slate-500 mt-0.5">Geciken ve yaklaşan ödemeleri tek tıkla tahsil edin veya hatırlatın</p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
          <!-- Gecikenler -->
          <div class="bg-white rounded-2xl border border-slate-200 shadow-2xs overflow-hidden">
            <div class="px-5 py-4 border-b border-slate-100 bg-rose-50/40 flex items-center justify-between">
              <h3 class="font-bold text-rose-900 text-sm">Geciken Ödemeler (${overdue.length})</h3>
              <span class="text-xs font-extrabold text-rose-700">${formatCurrency(overdue.reduce((a,b) => a+b.amount, 0))}</span>
            </div>
            <div class="divide-y divide-slate-100">
              ${overdue.length === 0 ? `<div class="p-6 text-center text-xs text-slate-500">Geciken ödeme bulunmuyor 🎉</div>` : overdue.map(p => {
                const s = getStudentById(p.studentId);
                return `
                  <div class="px-5 py-3.5 flex items-center justify-between gap-2">
                    <div>
                      <p class="text-sm font-semibold text-slate-900">${s?.name || ''}</p>
                      <p class="text-xs text-rose-600 font-medium">${formatCurrency(p.amount)} • Vade: ${p.dueDate}</p>
                    </div>
                    <div class="flex items-center gap-1.5">
                      <a href="${buildWhatsAppUrl(s.phone, getPaymentMessage(s, p))}" target="_blank" rel="noopener"
                        class="p-2 rounded-xl border border-slate-200 text-emerald-600 hover:bg-emerald-50">
                        <i data-lucide="message-circle" class="w-4 h-4"></i>
                      </a>
                      <button onclick="markPaymentPaid(${p.id})" class="px-3 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold">
                        Ödendi İşaretle
                      </button>
                    </div>
                  </div>
                `;
              }).join('')}
            </div>
          </div>

          <!-- Yaklaşanlar -->
          <div class="bg-white rounded-2xl border border-slate-200 shadow-2xs overflow-hidden">
            <div class="px-5 py-4 border-b border-slate-100 bg-amber-50/40 flex items-center justify-between">
              <h3 class="font-bold text-amber-900 text-sm">Yaklaşan Taksitler (${upcoming.length})</h3>
              <span class="text-xs font-extrabold text-amber-700">${formatCurrency(upcoming.reduce((a,b) => a+b.amount, 0))}</span>
            </div>
            <div class="divide-y divide-slate-100">
              ${upcoming.length === 0 ? `<div class="p-6 text-center text-xs text-slate-500">Yaklaşan ödeme bulunmuyor</div>` : upcoming.map(p => {
                const s = getStudentById(p.studentId);
                return `
                  <div class="px-5 py-3.5 flex items-center justify-between gap-2">
                    <div>
                      <p class="text-sm font-semibold text-slate-900">${s?.name || ''}</p>
                      <p class="text-xs text-slate-500">${formatCurrency(p.amount)} • Vade: ${p.dueDate}</p>
                    </div>
                    <button onclick="markPaymentPaid(${p.id})" class="px-3 py-2 rounded-xl bg-emerald-50 hover:bg-emerald-100 text-emerald-700 text-xs font-semibold">
                      Ödendi İşaretle
                    </button>
                  </div>
                `;
              }).join('')}
            </div>
          </div>
        </div>

        ${paid.length > 0 ? `
          <div class="mt-5 bg-white rounded-2xl border border-slate-200 shadow-2xs overflow-hidden">
            <div class="px-5 py-3.5 border-b border-slate-100 bg-emerald-50/40">
              <h3 class="font-bold text-emerald-900 text-sm">Bu Oturumda Tahsil Edilenler (${paid.length})</h3>
            </div>
            <div class="divide-y divide-slate-100">
              ${paid.map(p => {
                const s = getStudentById(p.studentId);
                return `
                  <div class="px-5 py-3 flex items-center justify-between text-sm">
                    <span class="font-medium text-slate-800">${s?.name || ''}</span>
                    <span class="font-bold text-emerald-600">+${formatCurrency(p.amount)} ✓</span>
                  </div>
                `;
              }).join('')}
            </div>
          </div>
        ` : ''}
      `;
    }

    // =========================================================================
    // VIEW 5: DENEME SINAVLARI
    // =========================================================================
    function renderExams() {
      return `
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
          <div>
            <h2 class="text-xl sm:text-2xl font-bold text-slate-900 tracking-tight">Deneme Sınavları</h2>
            <p class="text-xs sm:text-sm text-slate-500 mt-0.5">Öğrenci net karşılaştırmaları ve son sonuçlar</p>
          </div>
          <button onclick="openNewExamModal()" class="inline-flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-sm shadow-indigo-200">
            <i data-lucide="plus" class="w-4 h-4"></i>
            <span>Deneme Sonucu Gir</span>
          </button>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 shadow-2xs overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="bg-slate-50 border-b border-slate-200 text-[11px] font-bold text-slate-500 uppercase tracking-wider">
                  <th class="px-5 py-3.5">Öğrenci</th>
                  <th class="px-5 py-3.5">Sınav</th>
                  <th class="px-5 py-3.5 text-center">Matematik</th>
                  <th class="px-5 py-3.5 text-center">Türkçe</th>
                  <th class="px-5 py-3.5 text-center">Fen / Sos</th>
                  <th class="px-5 py-3.5 text-right">Toplam Net</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100 text-sm">
                ${state.exams.map(ex => {
                  const s = getStudentById(ex.studentId);
                  const total = (Number(ex.mat) + Number(ex.tur) + Number(ex.fen)).toFixed(2);
                  return `
                    <tr class="hover:bg-slate-50/80 transition">
                      <td class="px-5 py-3.5 font-semibold text-slate-900 whitespace-nowrap">${s?.name || '-'}</td>
                      <td class="px-5 py-3.5 text-slate-600 whitespace-nowrap">${ex.examName}</td>
                      <td class="px-5 py-3.5 text-center font-medium text-slate-700">${ex.mat}</td>
                      <td class="px-5 py-3.5 text-center font-medium text-slate-700">${ex.tur}</td>
                      <td class="px-5 py-3.5 text-center font-medium text-slate-700">${ex.fen}</td>
                      <td class="px-5 py-3.5 text-right">
                        <span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-700 font-bold text-xs">${total}</span>
                      </td>
                    </tr>
                  `;
                }).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    // =========================================================================
    // VIEW 6: AYARLAR
    // =========================================================================
    function renderSettings() {
      return `
        <div class="mb-5">
          <h2 class="text-xl sm:text-2xl font-bold text-slate-900 tracking-tight">Ayarlar</h2>
          <p class="text-xs sm:text-sm text-slate-500 mt-0.5">Kurum bilgileri ve otomatik WhatsApp mesaj şablonları</p>
        </div>

        <form onsubmit="handleSaveSettings(event)" class="bg-white rounded-2xl border border-slate-200 shadow-2xs p-5 sm:p-6 max-w-2xl space-y-5">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1.5">Kurum Adı</label>
            <input type="text" id="setting-inst-name" value="${state.settings.institutionName}" required
              class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1.5">Yoklama WhatsApp Mesaj Şablonu</label>
            <textarea id="setting-wa-att" rows="3" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500">${state.settings.waAttendanceTemplate}</textarea>
            <p class="text-[11px] text-slate-400 mt-1">Değişkenler: <code>[Veli Adı]</code>, <code>[Öğrenci Adı]</code>, <code>[Sınıf]</code>, <code>[Kurum Adı]</code></p>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1.5">Ödeme Hatırlatma WhatsApp Şablonu</label>
            <textarea id="setting-wa-pay" rows="3" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500">${state.settings.waPaymentTemplate}</textarea>
            <p class="text-[11px] text-slate-400 mt-1">Değişkenler: <code>[Veli Adı]</code>, <code>[Öğrenci Adı]</code>, <code>[Tutar]</code>, <code>[Vade]</code>, <code>[Kurum Adı]</code></p>
          </div>
          <div class="pt-2">
            <button type="submit" class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-sm shadow-indigo-200 transition">
              Değişiklikleri Kaydet
            </button>
          </div>
        </form>
      `;
    }

    function handleSaveSettings(e) {
      e.preventDefault();
      state.settings.institutionName = document.getElementById('setting-inst-name').value.trim();
      state.settings.waAttendanceTemplate = document.getElementById('setting-wa-att').value.trim();
      state.settings.waPaymentTemplate = document.getElementById('setting-wa-pay').value.trim();
      showToast('Ayarlar başarıyla güncellendi');
      render();
    }

    // =========================================================================
    // MODALS ACTIONS (Yeni Öğrenci & Yeni Deneme)
    // =========================================================================
    function openNewStudentModal() {
      const sel = document.getElementById('new-student-class');
      sel.innerHTML = state.classes.map(c => `<option value="${c.id}">${c.name}</option>`).join('');
      openModal('modal-new-student');
    }

    function handleAddStudent(e) {
      e.preventDefault();
      const name = document.getElementById('new-student-name').value.trim();
      const classId = document.getElementById('new-student-class').value;
      const parentName = document.getElementById('new-student-parent').value.trim();
      const phoneRaw = document.getElementById('new-student-phone').value.replace(/\D/g, '');
      const phone = phoneRaw.startsWith('90') ? phoneRaw : (phoneRaw.startsWith('0') ? '9' + phoneRaw : '90' + phoneRaw);

      state.students.unshift({
        id: Date.now(),
        name,
        classId,
        parentName,
        phone
      });
      e.target.reset();
      closeModal('modal-new-student');
      showToast(`${name} başarıyla kaydedildi`);
      render();
    }

    function openNewExamModal() {
      const sel = document.getElementById('exam-student-select');
      sel.innerHTML = state.students.map(s => `<option value="${s.id}">${s.name}</option>`).join('');
      openModal('modal-new-exam');
    }

    function handleAddExam(e) {
      e.preventDefault();
      state.exams.unshift({
        id: Date.now(),
        studentId: Number(document.getElementById('exam-student-select').value),
        examName: document.getElementById('exam-name-input').value.trim(),
        mat: Number(document.getElementById('exam-mat').value),
        tur: Number(document.getElementById('exam-tur').value),
        fen: Number(document.getElementById('exam-fen').value),
        date: todayStr
      });
      e.target.reset();
      closeModal('modal-new-exam');
      showToast('Deneme sonucu eklendi');
      navigate('exams');
    }

    // =========================================================================
    // INIT
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      initAttendanceDraft(state.attendanceDraft.selectedClassId);
      render();
    });
  </script>
</body>
</html>
