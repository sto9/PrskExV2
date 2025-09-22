<script setup lang="ts">
import { ref, computed } from 'vue'
import Tesseract from 'tesseract.js'

const fileInput = ref<HTMLInputElement | null>(null)
const imagePreview = ref<string>('')
const isProcessing = ref(false)
const progressText = ref('')

const perfectScore = ref<string>('')
const greatScore = ref<string>('')
const goodScore = ref<string>('')

const exScore = computed(() => {
  const perfect = perfectScore.value === '' ? 0 : Number(perfectScore.value)
  const great = greatScore.value === '' ? 0 : Number(greatScore.value)
  const good = goodScore.value === '' ? 0 : Number(goodScore.value)

  if (isNaN(perfect) || isNaN(great) || isNaN(good)) {
    return '<error>'
  }

  const score = perfect * 3 + great * 2 + good * 1
  return score > 0 ? score.toString() : ''
})

async function processImageWithCanvas(imageUrl: string, clipParam: number[]): Promise<string> {
  return new Promise((resolve) => {
    const img = new Image()
    img.crossOrigin = 'anonymous'
    img.onload = () => {
      const canvas = document.createElement('canvas')
      const ctx = canvas.getContext('2d')!

      // モノトーン処理
      canvas.width = img.width
      canvas.height = img.height
      ctx.drawImage(img, 0, 0)

      const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height)
      const data = imageData.data

      // グレースケール＋反転＋コントラスト調整
      for (let i = 0; i < data.length; i += 4) {
        // グレースケール
        const gray = data[i] * 0.299 + data[i + 1] * 0.587 + data[i + 2] * 0.114
        // 反転
        let value = 255 - gray
        // クリップ
        value = Math.max(clipParam[0] * 2.55, Math.min(255, value))
        // コントラスト調整
        const contrast = clipParam[1] / 50
        value = ((value / 255 - 0.5) * contrast + 0.5) * 255
        value = Math.max(0, Math.min(255, value))

        data[i] = value
        data[i + 1] = value
        data[i + 2] = value
      }

      ctx.putImageData(imageData, 0, 0)

      // クリップ処理
      const clipCanvas = document.createElement('canvas')
      const clipCtx = clipCanvas.getContext('2d')!
      clipCanvas.width = canvas.width * 3 / 8
      clipCanvas.height = canvas.height / 2

      clipCtx.drawImage(canvas,
        0, canvas.height / 2,
        clipCanvas.width, clipCanvas.height,
        0, 0,
        clipCanvas.width, clipCanvas.height
      )

      resolve(clipCanvas.toDataURL())
    }
    img.src = imageUrl
  })
}

async function getScoreArray(imageData: string): Promise<number[]> {
  progressText.value = 'Loading...'

  const result = await Tesseract.recognize(imageData, 'eng', {
    tessedit_pageseg_mode: '6'
  } as any)

  const text = result.data.text.replace(/[Oo]/g, '0')
  const words = text.split(/[\s\n]+/)
  console.log(words);

  // 厳密マッチ（4桁の数字）
  let numbers: number[] = []
  for (const word of words) {
    if (/^\d{4}$/.test(word)) {
      numbers.push(Number(word))
    }
  }
  if (numbers.length === 5) return numbers.slice(0, 3)

  // 緩和マッチ（数字以外を除去して4桁）
  numbers = []
  for (const word of words) {
    const cleaned = word.replace(/[^0-9]/g, '')
    if (cleaned.length === 4) {
      numbers.push(Number(cleaned))
    }
  }
  if (numbers.length === 5) return numbers.slice(0, 3)

  return []
}

async function handleFileSelect(event: Event) {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]
  if (!file) return

  resetForm(false)
  isProcessing.value = true

  const url = URL.createObjectURL(file)
  imagePreview.value = url

  const clipParams = [[0, 100], [50, 100], [60, 100], [50, 0]]
  let scores: number[] = []

  for (const param of clipParams) {
    try {
      const processedImage = await processImageWithCanvas(url, param)
      scores = await getScoreArray(processedImage)
      if (scores.length === 3) break
    } catch (error) {
      console.error('Processing error:', error)
    }
  }

  if (scores.length === 0) {
    progressText.value = 'エラー：読み取れませんでした'
  } else {
    perfectScore.value = scores[0].toString()
    greatScore.value = scores[1].toString()
    goodScore.value = scores[2].toString()
    progressText.value = ''
  }

  isProcessing.value = false
}

function resetForm(clearFile: boolean = true) {
  perfectScore.value = ''
  greatScore.value = ''
  goodScore.value = ''
  progressText.value = ''
  imagePreview.value = ''

  if (clearFile && fileInput.value) {
    fileInput.value.value = ''
  }
}
</script>

<template>
  <div class="container mx-auto px-4 max-w-4xl py-8">
    <div class="bg-gradient-to-br from-green-100 to-blue-100 rounded-3xl shadow-lg border border-gray-200 p-8">
    <!-- Image Preview -->
    <div class="bg-white rounded-lg shadow-md overflow-hidden mb-5">
      <div class="aspect-w-4 aspect-h-3 bg-gray-100">
        <img v-if="imagePreview" :src="imagePreview" class="w-full h-full object-contain" alt="Preview">
        <div v-else class="flex items-center justify-center h-64 text-gray-400">
          <svg class="w-16 h-16" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
          </svg>
        </div>
      </div>
    </div>

    <!-- Progress Text -->
    <div v-if="progressText" class="text-center mb-5">
      <p class="text-blue-600">{{ progressText }}</p>
    </div>

    <!-- File Upload -->
    <div class="mb-5">
      <input
        ref="fileInput"
        type="file"
        accept="image/*"
        @change="handleFileSelect"
        :disabled="isProcessing"
        class="block pl-2 w-full text-sm text-gray-900 border border-gray-300 rounded-lg cursor-pointer bg-gray-50 py-4 shadow-md
               focus:outline-none disabled:opacity-50 disabled:cursor-not-allowed
               file:mr-4 file:py-3 file:px-6 file:rounded-full file:border-0
               file:text-sm file:font-semibold file:bg-blue-50 file:text-blue-700
               hover:file:bg-blue-100"
      >
    </div>

    <!-- Score Inputs -->
    <div class="bg-white rounded-lg shadow-md p-6 mb-5">
      <div class="space-y-4">
        <div class="flex items-center">
          <label for="perfect" class="w-1/2 text-gray-700 font-medium">PERFECT</label>
          <input
            id="perfect"
            v-model="perfectScore"
            type="text"
            maxlength="10"
            placeholder="0"
            class="w-1/2 px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          >
        </div>

        <div class="flex items-center">
          <label for="great" class="w-1/2 text-gray-700 font-medium">GREAT</label>
          <input
            id="great"
            v-model="greatScore"
            type="text"
            maxlength="10"
            placeholder="0"
            class="w-1/2 px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          >
        </div>

        <div class="flex items-center">
          <label for="good" class="w-1/2 text-gray-700 font-medium">GOOD</label>
          <input
            id="good"
            v-model="goodScore"
            type="text"
            maxlength="10"
            placeholder="0"
            class="w-1/2 px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          >
        </div>
      </div>
    </div>

    <!-- EX-SCORE Display -->
    <div class="bg-white rounded-lg shadow-md p-6 mb-5">
      <div class="flex items-center justify-between">
        <span class="text-2xl font-bold text-gray-800">EX-SCORE</span>
        <span class="text-2xl font-bold text-blue-600">{{ exScore }}</span>
      </div>
    </div>

    <!-- Action Buttons -->
    <div class="flex justify-center space-x-4">
      <button
        @click="resetForm(true)"
        class="px-6 py-2 bg-red-600 text-white font-semibold rounded-lg hover:bg-red-700
               focus:outline-none focus:ring-2 focus:ring-red-500 transition-colors"
      >
        リセット
      </button>
    </div>
    </div>
  </div>
</template>