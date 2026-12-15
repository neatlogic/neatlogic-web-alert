<template>
  <TsTable
    v-if="response && response.eventList"
    class="mb-md"
    :theadList="theadList"
    :tbodyList="response.eventList"
    :hideAction="true"
    :fixedHeader="false"
  >
    <template v-slot:status="{ row }">
      <CommonStatus
        :statusName="row.statusText || $t('term.alert.selfcheck.pending')"
        :statusValue="row.error ? 'failed' : (row.status || 'pending')"
      ></CommonStatus>
    </template>
  </TsTable>
</template>
<script>
export default {
  components: {
    TsTable: () => import('@/resources/components/TsTable/TsTable.vue'),
    CommonStatus: () => import('@/resources/components/Status/CommonStatus.vue')
  },
  props: { response: { type: Object, default: null } },
  data() {
    return {
      theadList: [
        { key: 'name', title: this.$t('page.name') },
        { key: 'status', title: this.$t('page.status') },
        { key: 'auditId', title: this.$t('term.alert.selfcheck.auditid') }
      ]
    };
  }
};
</script>
