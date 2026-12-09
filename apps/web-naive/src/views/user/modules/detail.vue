<script lang="ts" setup>
import type { DataTableColumns, PaginationProps } from 'naive-ui';

import type { UserApi } from '#/api/user';

import { computed, h, reactive, ref } from 'vue';

import { useVbenDrawer } from '@vben/common-ui';
import { $t } from '@vben/locales';
import { formatDateTime } from '@vben/utils';

import {
  NAvatar,
  NButton,
  NCard,
  NDataTable,
  NDescriptions,
  NDescriptionsItem,
  NModal,
  NTag,
} from 'naive-ui';

import { userLoginLogsApi } from '#/api/user';

const userInfo = ref<null | UserApi.User>(null);
const loading = ref(false);
const logs = ref<UserApi.UserLoginLog[]>([]);

const pagination = reactive<PaginationProps>({
  page: 1,
  pageSize: 10,
  itemCount: 0,
  showSizePicker: true,
  pageSizes: [10, 20, 50],
  onUpdatePage: (page: number) => {
    pagination.page = page;
    fetchLoginLogs();
  },
  onUpdatePageSize: (pageSize: number) => {
    pagination.pageSize = pageSize;
    pagination.page = 1;
    fetchLoginLogs();
  },
});

const logModalVisible = ref(false);
const activeLog = ref<null | UserApi.UserLoginLog>(null);

function isSessionActive(log: UserApi.UserLoginLog): boolean {
  if (log.deletedAt) {
    return false;
  }
  if (!log.expiresAt) {
    return false;
  }
  return new Date(log.expiresAt).getTime() > Date.now();
}

function formatTime(val?: Date | null | string): string {
  if (!val) {
    return '-';
  }
  return formatDateTime(val);
}

function openLogDetail(row: UserApi.UserLoginLog) {
  activeLog.value = row;
  logModalVisible.value = true;
}

const columns = computed<DataTableColumns<UserApi.UserLoginLog>>(() => [
  {
    title: $t('user.loginTime'),
    key: 'createdAt',
    width: 170,
    render: (row) => formatTime(row.createdAt),
  },
  {
    title: $t('user.loginIp'),
    key: 'ipAddress',
    width: 140,
    ellipsis: { tooltip: true },
    render: (row) => row.ipAddress || '-',
  },
  {
    title: $t('user.ipRegion'),
    key: 'ipRegion',
    minWidth: 140,
    ellipsis: { tooltip: true },
    render: (row) => row.ipRegion || '-',
  },
  {
    title: $t('common.operation'),
    key: 'actions',
    width: 80,
    align: 'center',
    fixed: 'right',
    render: (row) =>
      h(
        NButton,
        {
          size: 'small',
          type: 'primary',
          quaternary: true,
          onClick: () => openLogDetail(row),
        },
        { default: () => $t('common.detail') },
      ),
  },
]);

async function fetchLoginLogs() {
  if (!userInfo.value?.id) {
    return;
  }
  loading.value = true;
  try {
    const res = await userLoginLogsApi(userInfo.value.id, {
      page: pagination.page,
      pageSize: pagination.pageSize,
    });
    logs.value = res.items || [];
    pagination.itemCount = res.total || 0;
  } finally {
    loading.value = false;
  }
}

const [Drawer, drawerApi] = useVbenDrawer<UserApi.User>({
  onOpenChange: async (isOpen) => {
    if (isOpen) {
      const data = drawerApi.getData();
      userInfo.value = data || null;
      pagination.page = 1;
      pagination.itemCount = 0;
      logs.value = [];
      if (data?.id) {
        await fetchLoginLogs();
      }
    } else {
      logModalVisible.value = false;
      activeLog.value = null;
    }
  },
});
</script>

<template>
  <Drawer
    class="w-[92vw] max-w-[1360px]"
    :title="$t('user.detailTitle')"
    :footer="false"
  >
    <div
      class="grid grid-cols-1 items-start gap-4 lg:grid-cols-[480px_minmax(0,1fr)]"
    >
      <!-- 左侧：用户基本信息 -->
      <NCard size="small" :title="$t('user.basicInfo')">
        <NDescriptions
          v-if="userInfo"
          :column="1"
          bordered
          label-placement="left"
          size="small"
          :label-style="{ width: '145px' }"
        >
          <NDescriptionsItem :label="$t('common.id')">
            {{ userInfo.id }}
          </NDescriptionsItem>
          <NDescriptionsItem :label="$t('user.avatar')">
            <NAvatar
              v-if="userInfo.avatar"
              round
              :size="36"
              :src="userInfo.avatar"
            />
            <span v-else>-</span>
          </NDescriptionsItem>
          <NDescriptionsItem :label="$t('user.account')">
            {{ userInfo.account || '-' }}
          </NDescriptionsItem>
          <NDescriptionsItem :label="$t('user.nickname')">
            {{ userInfo.nickname || '-' }}
          </NDescriptionsItem>
          <NDescriptionsItem :label="$t('user.mobile')">
            {{ userInfo.mobile || '-' }}
          </NDescriptionsItem>
          <NDescriptionsItem :label="$t('user.status')">
            <NTag
              size="small"
              :type="userInfo.status === 1 ? 'success' : 'error'"
            >
              {{
                userInfo.status === 1
                  ? $t('common.enableStatus')
                  : $t('common.disableStatus')
              }}
            </NTag>
          </NDescriptionsItem>
          <NDescriptionsItem :label="$t('user.lastLoginTime')">
            {{ formatTime(userInfo.lastLoginTime) }}
          </NDescriptionsItem>
          <NDescriptionsItem :label="$t('user.lastLoginIp')">
            {{ userInfo.lastLoginIp || '-' }}
          </NDescriptionsItem>
          <NDescriptionsItem :label="$t('user.miniOpenid')">
            <span class="break-all">{{ userInfo.miniOpenid || '-' }}</span>
          </NDescriptionsItem>
          <NDescriptionsItem :label="$t('user.offOpenid')">
            <span class="break-all">{{ userInfo.offOpenid || '-' }}</span>
          </NDescriptionsItem>
          <NDescriptionsItem :label="$t('user.wechatUnionid')">
            <span class="break-all">{{ userInfo.wechatUnionid || '-' }}</span>
          </NDescriptionsItem>
          <NDescriptionsItem :label="$t('user.createdAt')">
            {{ formatTime(userInfo.createdAt) }}
          </NDescriptionsItem>
          <NDescriptionsItem :label="$t('user.updatedAt')">
            {{ formatTime(userInfo.updatedAt) }}
          </NDescriptionsItem>
        </NDescriptions>
      </NCard>

      <!-- 右侧：登录记录 -->
      <NCard size="small" :title="$t('user.loginLogs')">
        <NDataTable
          remote
          size="small"
          :bordered="false"
          :loading="loading"
          :columns="columns"
          :data="logs"
          :pagination="pagination"
          :row-key="(row: UserApi.UserLoginLog) => row.id"
        />
      </NCard>
    </div>

    <!-- 登录记录详情弹窗 -->
    <NModal
      v-model:show="logModalVisible"
      preset="card"
      :title="$t('user.loginLogDetail')"
      style="width: 620px; max-width: 92vw"
    >
      <NDescriptions
        v-if="activeLog"
        :column="1"
        bordered
        label-placement="left"
        size="small"
        :label-style="{ width: '115px' }"
      >
        <NDescriptionsItem :label="$t('user.loginTime')">
          {{ formatTime(activeLog.createdAt) }}
        </NDescriptionsItem>
        <NDescriptionsItem :label="$t('user.loginIp')">
          {{ activeLog.ipAddress || '-' }}
        </NDescriptionsItem>
        <NDescriptionsItem :label="$t('user.ipRegion')">
          {{ activeLog.ipRegion || '-' }}
        </NDescriptionsItem>
        <NDescriptionsItem :label="$t('user.sessionStatus')">
          <NTag
            size="small"
            :type="isSessionActive(activeLog) ? 'success' : 'default'"
          >
            {{
              isSessionActive(activeLog)
                ? $t('user.sessionActive')
                : $t('user.sessionInactive')
            }}
          </NTag>
        </NDescriptionsItem>
        <NDescriptionsItem :label="$t('user.lastActiveAt')">
          {{ formatTime(activeLog.lastActiveAt) }}
        </NDescriptionsItem>
        <NDescriptionsItem :label="$t('user.expiresAt')">
          {{ formatTime(activeLog.expiresAt) }}
        </NDescriptionsItem>
        <NDescriptionsItem :label="$t('user.rememberMe')">
          {{ activeLog.rememberMe ? $t('user.yes') : $t('user.no') }}
        </NDescriptionsItem>
        <NDescriptionsItem :label="$t('user.clientInfo')">
          <div class="whitespace-pre-wrap break-all font-mono text-xs">
            {{ activeLog.clientInfo || '-' }}
          </div>
        </NDescriptionsItem>
      </NDescriptions>
    </NModal>
  </Drawer>
</template>
