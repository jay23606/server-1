<!--
  - SPDX-FileCopyrightText: 2026 Nextcloud GmbH and Nextcloud contributors
  - SPDX-License-Identifier: AGPL-3.0-or-later
-->

<script setup lang="ts">
import { showError } from '@nextcloud/dialogs'
import { t } from '@nextcloud/l10n'
import { computed, inject, onMounted, ref } from 'vue'
import NcSelect from '@nextcloud/vue/components/NcSelect'
import logger from '../../../../logger.ts'
import { useUsersStore } from '../../store/users.ts'
import { formDataKey } from './injectionKeys.ts'

const usersStore = useUsersStore()

const formData = inject(formDataKey)!

const knownDepartments = ref<string[]>([])
const loading = ref(false)

// Suggest existing names first, so a new spelling of an existing department is a deliberate choice
const options = computed(() => [...new Set([...knownDepartments.value, ...formData.departments])])

onMounted(async () => {
	loading.value = true
	try {
		knownDepartments.value = await usersStore.fetchDepartmentNames()
	} catch (error) {
		logger.error('Failed to load department names', { error })
		showError(t('settings', 'Failed to load the existing departments'))
	} finally {
		loading.value = false
	}
})

/**
 * Reuse the existing spelling when a typed department only differs by case.
 *
 * @param departments The selected department names
 */
function onDepartmentsChange(departments: string[]) {
	formData.departments = departments.map((department) => {
		const trimmed = department.trim()
		return knownDepartments.value.find((known) => known.toLocaleLowerCase() === trimmed.toLocaleLowerCase()) ?? trimmed
	}).filter((department, index, all) => department !== '' && all.indexOf(department) === index)
}
</script>

<template>
	<div class="user-form__item user-form__departments">
		<NcSelect
			:modelValue="formData.departments"
			class="user-form__select"
			:inputLabel="t('settings', 'Departments')"
			:placeholder="t('settings', 'Search or add a department…')"
			:options="options"
			:loading="loading"
			multiple
			taggable
			@update:modelValue="onDepartmentsChange" />
	</div>
</template>
