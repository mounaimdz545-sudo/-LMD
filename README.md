# -LMD
"An LMD GPA calculator for university students. Supports catch-up exams, weighted modules, and offline data storage
import { useState, useCallback, useEffect } from 'react'
import type { Semester, Module } from './types'
import { generateId, parseNumber, round2, clampGrade, formatGrade } from './lib/utils'
import Header from './components/Header'
import ModuleRow from './components/ModuleRow'
import SemesterSelector from './components/SemesterSelector'
import StatsPanel from './components/StatsPanel'
import ExportPanel from './components/ExportPanel'
import { Calculator, BookOpen, TrendingUp, GraduationCap } from 'lucide-react'

function createDefaultModule(): Module {
  return {
    id: generateId(),
    name: 'مادة جديدة',
    coef: 1,
    td: '',
    exam: '',
    rat: '',
    type: 'mixed',
  }
}

function createDefaultSemester(id: string, name: string): Semester {
  return {
    id,
    name,
    modules: [
      { ...createDefaultModule(), name: 'مادة 1' },
      { ...createDefaultModule(), name: 'مادة 2' },
    ],
  }
}

function loadData(): Semester[] {
  try {
    const saved = localStorage.getItem('gpa_lmd_v3')
    if (saved) {
      const parsed = JSON.parse(saved)
      if (Array.isArray(parsed) && parsed.length > 0) return parsed
    }
  } catch (e) {
    console.warn('Failed to load data')
  }
  return [
    createDefaultSemester('sem1', 'الفصل الأول'),
    createDefaultSemester('sem2', 'الفصل الثاني'),
  ]
}

export interface CalculatedModule extends Module {
  grade: number
  finalExam: number
  usedRat: boolean
}

export function calculateModule(mod: Module): CalculatedModule {
  const tdVal = parseNumber(mod.td)
  const examVal = parseNumber(mod.exam)
  const ratVal = parseNumber(mod.rat)

  // نأخذ الأكبر بين الامتحان والاستدراك
  const hasRat = mod.rat !== '' && mod.rat !== null && mod.rat !== undefined
  const finalExam = hasRat ? Math.max(examVal, ratVal) : examVal
  const usedRat = hasRat && ratVal > examVal

  let grade = 0
  if (mod.type === 'td_only') {
    // امتحان في TD فقط
    grade = tdVal
  } else if (mod.type === 'exam_only') {
    // امتحان نهائي فقط
    grade = finalExam
  } else {
    // نظام 40/60 المختلط
    // إذا لم يكن هناك TD نستخدم الامتحان فقط
    if (mod.td === '' || mod.td === null || mod.td === undefined) {
      grade = finalExam
    } else {
      grade = (tdVal * 0.4) + (finalExam * 0.6)
    }
  }

  return {
    ...mod,
    grade: clampGrade(round2(grade)),
    finalExam,
    usedRat,
  }
}

export function calculateSemester(semester: Semester) {
  let totalPoints = 0
  let totalCoef = 0
  const calculatedModules: CalculatedModule[] = []

  for (const mod of semester.modules) {
    const calc = calculateModule(mod)
    calculatedModules.push(calc)
    const coef = typeof calc.coef === 'number' ? calc.coef : parseNumber(calc.coef)
    totalPoints += calc.grade * coef
    totalCoef += coef
  }

  const average = totalCoef > 0 ? round2(totalPoints / totalCoef) : 0

  return {
    semester,
    calculatedModules,
    average,
    totalCoef,
    totalModules: semester.modules.length,
  }
}

export default function App() {
  const [semesters, setSemesters] = useState<Semester[]>(loadData)
  const [activeSemester, setActiveSemester] = useState<string>('sem1')
  const [showExport, setShowExport] = useState(false)
  const [showStats, setShowStats] = useState(false)

  const currentSemester = semesters.find((s) => s.id === activeSemester) || semesters[0]
  const result = calculateSemester(currentSemester)

  // حساب المعدل السنوي
  const sem1Result = calculateSemester(semesters[0])
  const sem2Result = calculateSemester(semesters[1])
  const yearAverage = round2((sem1Result.average + sem2Result.average) / 2)

  const saveData = useCallback((data: Semester[]) => {
    setSemesters(data)
    try {
      localStorage.setItem('gpa_lmd_v3', JSON.stringify(data))
    } catch (e) {
      console.warn('Save failed')
    }
  }, [])

  const updateModule = useCallback(
    (semesterId: string, moduleId: string, field: keyof Module, value: string) => {
      const newSemesters = semesters.map((s) => {
        if (s.id !== semesterId) return s
        return {
          ...s,
          modules: s.modules.map((m) => {
            if (m.id !== moduleId) return m
            return { ...m, [field]: value }
          }),
        }
      })
      saveData(newSemesters)
    },
    [semesters, saveData]
  )

  const addModule = useCallback(() => {
    const newSemesters = semesters.map((s) => {
      if (s.id !== activeSemester) return s
      return {
        ...s,
        modules: [...s.modules, { ...createDefaultModule(), name: `مادة ${s.modules.length + 1}` }],
      }
    })
    saveData(newSemesters)
  }, [semesters, activeSemester, saveData])

  const deleteModule = useCallback(
    (moduleId: string) => {
      const sem = semesters.find((s) => s.id === activeSemester)
      if (sem && sem.modules.length <= 1) return
      const newSemesters = semesters.map((s) => {
        if (s.id !== activeSemester) return s
        return { ...s, modules: s.modules.filter((m) => m.id !== moduleId) }
      })
      saveData(newSemesters)
    },
    [semesters, activeSemester, saveData]
  )

  const updateSemesterName = useCallback(
    (semesterId: string, name: string) => {
      const newSemesters = semesters.map((s) => {
        if (s.id !== semesterId) return s
        return { ...s, name }
      })
      saveData(newSemesters)
    },
    [semesters, saveData]
  )

  const resetAll = useCallback(() => {
    if (confirm('هل أنت متأكد من مسح جميع البيانات؟')) {
      const defaultData = [
        createDefaultSemester('sem1', 'الفصل الأول'),
        createDefaultSemester('sem2', 'الفصل الثاني'),
      ]
      saveData(defaultData)
    }
  }, [saveData])

  // إشعار حفظ
  const [saveNotification, setSaveNotification] = useState(false)
  useEffect(() => {
    setSaveNotification(true)
    const timer = setTimeout(() => setSaveNotification(false), 800)
    return () => clearTimeout(timer)
  }, [semesters])

  return (
    <div className="min-h-screen bg-slate-950 text-slate-100 pb-20">
      {/* Header */}
      <Header
        average={result.average}
        yearAverage={yearAverage}
        saveNotification={saveNotification}
        onToggleStats={() => setShowStats(!showStats)}
        onToggleExport={() => setShowExport(!showExport)}
        onReset={resetAll}
      />

      {/* Main Content */}
      <main className="max-w-6xl mx-auto px-4 pt-6">
        {/* Stats Panel */}
        {showStats && (
          <StatsPanel
            sem1Result={sem1Result}
            sem2Result={sem2Result}
            yearAverage={yearAverage}
          />
        )}

        {/* Export Panel */}
        {showExport && <ExportPanel semesters={semesters} result={result} />}

        {/* Semester Selector */}
        <SemesterSelector
          semesters={semesters}
          activeSemester={activeSemester}
          onSelect={setActiveSemester}
          onUpdateName={updateSemesterName}
        />

        {/* Current Semester Card */}
        <div className="glass-card p-6 mb-6">
          {/* Module Header */}
          <div className="hidden md:grid grid-cols-12 gap-3 mb-3 text-xs font-bold text-slate-400 px-2">
            <div className="col-span-3">المادة</div>
            <div className="col-span-1 text-center">المعامل</div>
            <div className="col-span-1 text-center">النوع</div>
            <div className="col-span-2 text-center">TD</div>
            <div className="col-span-2 text-center">الإمتحان</div>
            <div className="col-span-2 text-center">الاستدراك</div>
            <div className="col-span-1 text-center">المعدل</div>
          </div>

          {/* Module Rows */}
          <div className="space-y-2">
            {currentSemester.modules.map((mod) => (
              <ModuleRow
                key={mod.id}
                module={mod}
                calculated={result.calculatedModules.find((c) => c.id === mod.id)!}
                onUpdate={(field, value) => updateModule(activeSemester, mod.id, field, value)}
                onDelete={() => deleteModule(mod.id)}
              />
            ))}
          </div>

          {/* Add Module Button */}
          <button
            onClick={addModule}
            className="w-full mt-4 py-3 border-2 border-dashed border-blue-500/40 text-blue-400 
                       hover:border-blue-500 hover:text-white hover:bg-blue-500/10 rounded-xl 
                       transition-all text-sm font-bold flex items-center justify-center gap-2"
          >
            <Calculator className="w-4 h-4" />
            إضافة مادة
          </button>
        </div>

        {/* Semester Summary */}
        <div className="glass-card p-6 mb-6">
          <div className="grid grid-cols-1 sm:grid-cols-3 gap-6">
            <div className="text-center p-4 bg-slate-900/60 rounded-xl border border-slate-700/50">
              <div className="flex items-center justify-center gap-2 mb-2">
                <BookOpen className="w-5 h-5 text-blue-400" />
                <p className="text-sm text-slate-400 font-medium">إجمالي المعاملات</p>
              </div>
              <p className="text-3xl font-extrabold text-white">{result.totalCoef}</p>
            </div>
            <div className="text-center p-4 bg-slate-900/60 rounded-xl border border-slate-700/50">
              <div className="flex items-center justify-center gap-2 mb-2">
                <TrendingUp className="w-5 h-5 text-emerald-400" />
                <p className="text-sm text-slate-400 font-medium">عدد المواد</p>
              </div>
              <p className="text-3xl font-extrabold text-white">{result.totalModules}</p>
            </div>
            <div className="text-center p-4 bg-slate-900/60 rounded-xl border border-slate-700/50">
              <div className="flex items-center justify-center gap-2 mb-2">
                <GraduationCap className="w-5 h-5 text-amber-400" />
                <p className="text-sm text-slate-400 font-medium">حالة الفصل</p>
              </div>
              <p
                className={`text-2xl font-extrabold ${
                  result.average >= 10 ? 'text-emerald-400' : 'text-red-400'
                }`}
              >
                {result.average >= 10 ? 'ناجح ✓' : 'راسب ✗'}
              </p>
            </div>
          </div>
        </div>

        {/* Year Average */}
        <div className="glass-card p-6 text-center border-2 border-blue-500/30 bg-blue-500/5">
          <p className="text-sm text-slate-400 font-medium mb-2">المعدل السنوي (الفصلان)</p>
          <p className="text-5xl font-extrabold text-gradient">{formatGrade(yearAverage)}</p>
          <p
            className={`text-lg font-bold mt-2 ${
              yearAverage >= 10 ? 'text-emerald-400' : 'text-red-400'
            }`}
          >
            {yearAverage >= 10 ? 'السنة ناجحة ✓' : 'السنة راسبة ✗'}
          </p>
        </div>
      </main>

      {/* Footer */}
      <footer className="fixed bottom-0 left-0 right-0 glass border-t border-slate-700/50 p-3 text-center text-xs text-slate-500 no-print z-50">
        <p>نظام LMD • حساب تلقائي مع دعم التعويض والاستدراك • يدعم TD فقط / امتحان فقط / 40-60</p>
      </footer>
    </div>
  )
}
