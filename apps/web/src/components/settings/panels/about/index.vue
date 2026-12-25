<template>
  <div class="about">
    <section class="aboutCard brandCard">
      <div class="brandMark" aria-hidden="true">B</div>
      <div class="brandInfo">
        <h3>@不吃排骨-AI版</h3>
        <p>从故事到成片·全流程工作台</p>
      </div>
    </section>

    <section class="aboutCard">
      <h4 class="cardTitle">你的项目，你的模型</h4>
      <p class="cardText">剧本、资产、镜头和候选版本保存在自己的项目文件夹。模型服务商由你选择，不默认绑定中转平台，不把你的密钥放进安装包。</p>
    </section>

    <section class="aboutCard">
      <h4 class="cardTitle">联系</h4>
      <div class="contactRow">
        <community-qr-img class="contactQr" :size="160" />
        <div class="contactInfo">
          <p class="contactName">@不吃排骨-AI版·微信</p>
          <p class="contactHint">使用微信扫一扫。</p>
        </div>
      </div>
    </section>

    <section class="aboutCard">
      <h4 class="cardTitle">开源组件与许可</h4>
      <p class="versionLine">当前版本：v{{ currentVersion }}</p>
      <p class="cardText">
        本工作台（Toonflow）使用 HBAI-Ltd 开源的 Toonflow 项目，采用 Vue Flow 无限画布与 Electrobun 桌面内核，基于 Vue 3 / Bun 开发，遵循 MIT 许可。工作台新增的功能与编排与原上游来源分别记录，不宣称全部底层代码原创。
      </p>
      <p class="copyrightLine">Toonflow · Copyright © 2026 HBAI-Ltd · MIT</p>
      <a class="licenseLink" :href="licenseUrl" target="_blank" rel="noopener noreferrer">
        查看所用版本的许可证
        <icon-external-link :size="14" aria-hidden="true" />
      </a>
      <p class="licenseNote">随工程保留 LICENSE：其他依赖及素材继续适用各自许可。非商业使用也不等于可以豁免版权声明。</p>
    </section>
  </div>
</template>

<script setup lang="ts">
import { computed } from "vue";
import { IconExternalLink } from "@tabler/icons-vue";
import communityQrImg from "@/components/communityQrImg.vue";
import { desktopUpdateSnapshot as snapshot } from "@/stores/desktopUpdate";

const licenseUrl = "https://github.com/HBAI-Ltd/Toonflow-app/blob/master/LICENSE";
const currentVersion = computed(() => snapshot.value?.version || import.meta.env.appVersion);
</script>

<style lang="scss" scoped>
.about {
  display: flex;
  flex-direction: column;
  gap: 12px;

  .aboutCard {
    padding: 18px 20px;
    border: 1px solid var(--el-border-color-lighter);
    border-radius: calc(var(--ui-radius) * 1.25);
    background: var(--el-fill-color-lighter);

    .cardTitle {
      margin: 0 0 12px;
      color: var(--el-text-color-primary);
      font-size: 15px;
      font-weight: 600;
    }

    .cardText {
      margin: 0;
      color: var(--el-text-color-regular);
      font-size: 13px;
      line-height: 1.75;
      overflow-wrap: anywhere;
    }
  }

  .brandCard {
    display: flex;
    align-items: center;
    gap: 14px;

    .brandMark {
      display: grid;
      place-items: center;
      flex: none;
      width: 52px;
      height: 52px;
      border-radius: 14px;
      background: #2563eb;
      color: #ffffff;
      font-size: 26px;
      font-weight: 700;
    }

    .brandInfo {
      min-width: 0;

      h3 {
        margin: 0 0 6px;
        color: var(--el-text-color-primary);
        font-size: 20px;
        font-weight: 700;
      }

      p {
        margin: 0;
        color: var(--el-text-color-secondary);
        font-size: 13px;
      }
    }
  }

  .contactRow {
    display: flex;
    align-items: center;
    gap: 16px;

    .contactQr {
      padding: 8px;
      border-radius: 10px;
      background: #ffffff;
      box-sizing: content-box;
    }

    .contactInfo {
      min-width: 0;

      .contactName {
        margin: 0 0 8px;
        color: var(--el-text-color-primary);
        font-size: 14px;
        font-weight: 500;
      }

      .contactHint {
        margin: 0;
        color: var(--el-text-color-secondary);
        font-size: 13px;
      }
    }
  }

  .versionLine {
    margin: 0 0 12px;
    color: var(--el-text-color-regular);
    font-size: 13px;
    font-weight: 500;
  }

  .copyrightLine {
    margin: 14px 0 10px;
    color: var(--el-text-color-primary);
    font-size: 13px;
    font-weight: 600;
  }

  .licenseLink {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    color: var(--el-color-primary);
    font-size: 13px;
    text-decoration: none;

    &:hover { text-decoration: underline; }
  }

  .licenseNote {
    margin: 16px 0 0;
    padding-top: 12px;
    border-top: 1px solid var(--el-border-color-lighter);
    color: var(--el-text-color-secondary);
    font-size: 12px;
    line-height: 1.6;
  }
}
</style>
