<template>
  <q-page padding>
    <div class="text-h4 q-mb-md">
      Version Control + Docker Demo (Quasar)
    </div>

    <!-- Git Workflow -->
    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">
          Git Workflow (ตัวอย่างขั้นตอนทำงาน)
        </div>

        <q-list bordered separator class="q-mt-sm">
          <q-item
            v-for="(step, index) in gitSteps"
            :key="index"
          >
            <q-item-section avatar>
              <q-badge>{{ index + 1 }}</q-badge>
            </q-item-section>

            <q-item-section>
              <q-item-label>{{ step.title }}</q-item-label>
              <q-item-label caption>
                {{ step.detail }}
              </q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <!-- Docker Concepts -->
    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">
          Docker Concepts (สรุปสั้น ๆ)
        </div>

        <q-list bordered separator class="q-mt-sm">
          <q-item
            v-for="(item, index) in dockerItems"
            :key="index"
          >
            <q-item-section>
              <q-item-label>{{ item.title }}</q-item-label>
              <q-item-label caption>
                {{ item.detail }}
              </q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <!-- Docker Quick Reference -->
    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">
          Docker Quick Reference
        </div>

        <q-list bordered separator class="q-mt-sm">
          <q-item
            v-for="(item, index) in dockerCommands"
            :key="index"
          >
            <q-item-section>
              <q-item-label class="text-weight-bold">
                {{ item.command }}
              </q-item-label>

              <q-item-label caption>
                {{ item.detail }}
              </q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <!-- Express API Data -->
    <q-card>
      <q-card-section>
        <div class="text-h6">ข้อมูลจาก Express API</div>

        <q-spinner v-if="loading" color="primary" size="2em" aria-label="กำลังโหลด" />
        <q-banner v-else-if="apiError" class="bg-red-1 text-red-9" role="alert">
          {{ apiError }}
        </q-banner>
        <q-list v-else-if="apiData" bordered separator class="q-mt-sm">
          <q-item v-for="(item, key) in apiData" :key="key">
            <q-item-section>
              <q-item-label>{{ item.title }}</q-item-label>
              <q-item-label caption>{{ item.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>

        <q-btn
          class="q-mt-md"
          color="primary"
          label="โหลดข้อมูลใหม่"
          :disable="loading"
          @click="fetchData"
        />
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import axios from 'axios'

const gitSteps = [
  {
    title: 'แก้โค้ด Quasar ใน src/',
    detail: 'เพิ่มหน้า / component ใหม่ เช่น IndexPage.vue, Layout ต่าง ๆ',
  },
  {
    title: 'ตรวจสอบสถานะไฟล์',
    detail: 'ใช้คำสั่ง git status ดูว่าไฟล์ไหนเปลี่ยนแปลงบ้าง',
  },
  {
    title: 'เพิ่มไฟล์เข้า staging',
    detail: 'ใช้ git add เพื่อเตรียมไฟล์ก่อนบันทึก',
  },
  {
    title: 'สร้าง commit พร้อมข้อความแบบ Conventional Commits',
    detail: 'เช่น feat: add Git workflow demo page',
  },
  {
    title: 'push ขึ้น GitHub',
    detail: 'ใช้ git push -u origin feature/quasar-demo แล้วเปิด Pull Request',
  },
]

const dockerItems = [
  {
    title: 'Image',
    detail: 'แพ็กเกจที่มีไฟล์และการตั้งค่าที่ใช้สร้าง Container',
  },
  {
    title: 'Container',
    detail: 'ตัวที่สร้างจาก Image และกำลังรันโปรแกรมอยู่',
  },
  {
    title: 'Volume',
    detail: 'ใช้เก็บข้อมูลให้คงอยู่ แม้ Container จะถูกลบ',
  },
  {
    title: 'Network',
    detail: 'ช่วยให้บริการต่าง ๆ ใน Docker ติดต่อสื่อสารกันได้',
  },
]

const dockerCommands = [
  {
    command: 'docker images',
    detail: 'แสดงรายการ Docker Image ที่มีอยู่ในเครื่อง',
  },
  {
    command: 'docker ps',
    detail: 'แสดง Container ที่กำลังทำงานอยู่',
  },
  {
    command: 'docker ps -a',
    detail: 'แสดง Container ทั้งหมด รวมถึงตัวที่หยุดทำงาน',
  },
  {
    command: 'docker build -t my-app .',
    detail: 'สร้าง Docker Image จาก Dockerfile ในโฟลเดอร์ปัจจุบัน',
  },
  {
    command: 'docker compose up -d',
    detail: 'สร้างและเริ่มบริการตามไฟล์ Docker Compose แบบเบื้องหลัง',
  },
  {
    command: 'docker compose down',
    detail: 'หยุดและลบ Container กับ Network ที่ Compose สร้างขึ้น',
  },
]

const apiData = ref(null)
const loading = ref(false)
const apiError = ref('')

async function fetchData() {
  loading.value = true
  apiError.value = ''

  try {
    const { data } = await axios.get('/api/demo', { timeout: 5000 })
    apiData.value = data
  } catch {
    apiError.value = 'โหลดข้อมูลจาก Express API ไม่สำเร็จ ลองกดโหลดข้อมูลใหม่'
  } finally {
    loading.value = false
  }
}

onMounted(fetchData)
</script>