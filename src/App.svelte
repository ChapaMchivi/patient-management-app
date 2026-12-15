<script lang="ts">
  import { onMount } from 'svelte';
  import axios from 'axios';

  type Mode = 'live' | 'demo';

  interface FhirHumanName {
    use?: string;
    family?: string;
    given?: string[];
  }

  interface FhirContactPoint {
    system?: string;
    value?: string;
    use?: string;
  }

  interface FhirPatient {
    resourceType: 'Patient';
    id?: string;
    name?: FhirHumanName[];
    gender?: 'male' | 'female' | 'other' | 'unknown' | string;
    birthDate?: string;
    telecom?: FhirContactPoint[];
  }

  interface FhirBundleLink {
    relation: string;
    url: string;
  }

  interface FhirBundleEntry {
    resource?: FhirPatient;
  }

  interface FhirBundle {
    resourceType: 'Bundle';
    total?: number;
    link?: FhirBundleLink[];
    entry?: FhirBundleEntry[];
  }

  interface PatientRow {
    id: string;
    firstName: string;
    lastName: string;
    fullName: string;
    gender: string;
    birthDate: string;
    phone: string;
    raw: FhirPatient;
  }

  const FHIR_BASE_URL = 'https://hapi.fhir.org/baseR4';

  const INITIAL_DEMO_PATIENTS: FhirPatient[] = [
    {
      resourceType: 'Patient',
      id: 'demo-1001',
      name: [{ use: 'official', family: 'Stokes', given: ['Berta'] }],
      gender: 'female',
      birthDate: '2000-02-14',
      telecom: [{ system: 'phone', value: '555-345-9634', use: 'mobile' }]
    },
    {
      resourceType: 'Patient',
      id: 'demo-1002',
      name: [{ use: 'official', family: 'Alvarez', given: ['Jordan'] }],
      gender: 'male',
      birthDate: '1988-09-22',
      telecom: [{ system: 'phone', value: '+1-555-0192', use: 'mobile' }]
    },
    {
      resourceType: 'Patient',
      id: 'demo-1003',
      name: [{ use: 'official', family: 'Abad', given: ['Jenny'] }],
      gender: 'female',
      birthDate: '1990-07-08',
      telecom: [{ system: 'phone', value: '09981112233', use: 'home' }]
    },
    {
      resourceType: 'Patient',
      id: 'demo-1004',
      name: [{ use: 'official', family: 'Aaronson', given: ['Harry'] }],
      gender: 'male',
      birthDate: '1992-11-01',
      telecom: [{ system: 'phone', value: '555-234-8890', use: 'work' }]
    },
    {
      resourceType: 'Patient',
      id: 'demo-1005',
      name: [{ use: 'official', family: 'Okafor', given: ['Amara'] }],
      gender: 'female',
      birthDate: '1985-04-19',
      telecom: [{ system: 'phone', value: '555-876-4321', use: 'mobile' }]
    },
    {
      resourceType: 'Patient',
      id: 'demo-1006',
      name: [{ use: 'official', family: 'Chen', given: ['Marcus'] }],
      gender: 'other',
      birthDate: '1995-12-03',
      telecom: [{ system: 'phone', value: '555-654-1122', use: 'mobile' }]
    }
  ];

  // Mode & dataset state
  let mode: Mode = 'live';
  let demoStore: FhirPatient[] = structuredClone(INITIAL_DEMO_PATIENTS);
  let patients: PatientRow[] = [];

  // Create / Update form state
  let editingPatient: PatientRow | null = null;
  let firstName = '';
  let lastName = '';
  let gender = '';
  let birthDate = '';
  let phone = '';
  let formErrors: Record<string, string> = {};
  let submitting = false;

  // Search, sort, and pagination state
  let searchName = '';
  let searchPhone = '';
  let sortBy = 'family,given';
  let pageSize = 10;
  let currentPage = 1;
  let nextUrl: string | null = null;
  let prevUrl: string | null = null;
  let hasNextDemo = false;
  let hasPrevDemo = false;

  // UI feedback & delete state
  let loading = false;
  let deletingId: string | null = null;
  let confirmDeleteId: string | null = null;
  let statusMessage = '';
  let errorMessage = '';

  function formatGender(g?: string): string {
    if (!g) return 'Unknown';
    return g.charAt(0).toUpperCase() + g.slice(1).toLowerCase();
  }

  function mapFhirPatientToRow(resource: FhirPatient): PatientRow | null {
    if (!resource.id) return null;

    const primaryName = resource.name?.[0];
    const given = primaryName?.given?.join(' ').trim() || '';
    const family = primaryName?.family?.trim() || '';
    const fullName = `${given} ${family}`.trim();

    // Filter out malformed/unnamed sandbox records
    if (!fullName) return null;

    const phoneEntry =
      resource.telecom?.find((t) => t.system === 'phone' && t.value?.trim()) ||
      resource.telecom?.find((t) => t.value?.trim());

    return {
      id: resource.id,
      firstName: given,
      lastName: family,
      fullName,
      gender: formatGender(resource.gender),
      birthDate: resource.birthDate || '—',
      phone: phoneEntry?.value?.trim() || '—',
      raw: resource
    };
  }

  function validateForm(): boolean {
    const errors: Record<string, string> = {};
    const trimmedFirst = firstName.trim();
    const trimmedLast = lastName.trim();
    const trimmedPhone = phone.trim();

    if (!trimmedFirst) {
      errors.firstName = 'First name is required.';
    } else if (!/^[A-Za-zÀ-ÖØ-öø-ÿ' -]{1,50}$/.test(trimmedFirst)) {
      errors.firstName = 'Enter a valid first name.';
    }

    if (!trimmedLast) {
      errors.lastName = 'Last name is required.';
    } else if (!/^[A-Za-zÀ-ÖØ-öø-ÿ' -]{1,50}$/.test(trimmedLast)) {
      errors.lastName = 'Enter a valid last name.';
    }

    if (!gender) {
      errors.gender = 'Please select a gender.';
    }

    if (!birthDate) {
      errors.birthDate = 'Date of birth is required.';
    } else {
      const dob = new Date(birthDate);
      const today = new Date();
      if (Number.isNaN(dob.getTime())) {
        errors.birthDate = 'Enter a valid date.';
      } else if (dob > today) {
        errors.birthDate = 'Date of birth cannot be in the future.';
      }
    }

    if (!trimmedPhone) {
      errors.phone = 'Phone number is required.';
    } else if (!/^[+()0-9\s.-]{7,20}$/.test(trimmedPhone)) {
      errors.phone = 'Enter a valid phone number (7–20 digits/characters).';
    }

    formErrors = errors;
    return Object.keys(errors).length === 0;
  }

  function buildFhirPayload(existing?: FhirPatient): FhirPatient {
    const otherTelecoms =
      existing?.telecom?.filter((t) => t.system !== 'phone') || [];

    return {
      ...(existing || {}),
      resourceType: 'Patient',
      ...(existing?.id ? { id: existing.id } : {}),
      name: [
        {
          use: 'official',
          family: lastName.trim(),
          given: [firstName.trim()]
        }
      ],
      gender: gender.toLowerCase(),
      birthDate,
      telecom: [
        {
          system: 'phone',
          value: phone.trim(),
          use: 'mobile'
        },
        ...otherTelecoms
      ]
    };
  }

  function resetForm() {
    editingPatient = null;
    firstName = '';
    lastName = '';
    gender = '';
    birthDate = '';
    phone = '';
    formErrors = {};
  }

  function startEditPatient(row: PatientRow) {
    errorMessage = '';
    statusMessage = '';
    formErrors = {};
    editingPatient = row;
    firstName = row.firstName;
    lastName = row.lastName;
    gender = row.raw.gender?.toLowerCase() || '';
    birthDate = row.birthDate !== '—' ? row.birthDate : '';
    phone = row.phone !== '—' ? row.phone : '';

    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function applyDemoQuery(page = 1) {
    let filtered = demoStore
      .map(mapFhirPatientToRow)
      .filter((row): row is PatientRow => row !== null);

    if (searchName.trim()) {
      const q = searchName.trim().toLowerCase();
      filtered = filtered.filter((p) => p.fullName.toLowerCase().includes(q));
    }

    if (searchPhone.trim()) {
      const q = searchPhone.trim().toLowerCase();
      filtered = filtered.filter((p) => p.phone.toLowerCase().includes(q));
    }

    filtered.sort((a, b) => {
      if (sortBy === '-family,-given') {
        return b.lastName.localeCompare(a.lastName) || b.firstName.localeCompare(a.firstName);
      }
      if (sortBy === 'birthdate') {
        return a.birthDate.localeCompare(b.birthDate);
      }
      if (sortBy === '-birthdate') {
        return b.birthDate.localeCompare(a.birthDate);
      }
      return a.lastName.localeCompare(b.lastName) || a.firstName.localeCompare(b.firstName);
    });

    const totalPages = Math.max(1, Math.ceil(filtered.length / pageSize));
    const safePage = Math.min(Math.max(1, page), totalPages);
    const start = (safePage - 1) * pageSize;

    currentPage = safePage;
    patients = filtered.slice(start, start + pageSize);
    hasPrevDemo = safePage > 1;
    hasNextDemo = safePage < totalPages;
    nextUrl = null;
    prevUrl = null;
  }

  async function fetchPatients(targetUrl?: string, targetPage = 1) {
    loading = true;
    errorMessage = '';
    confirmDeleteId = null;

    if (mode === 'demo') {
      applyDemoQuery(targetPage);
      loading = false;
      return;
    }

    try {
      let response;
      if (targetUrl) {
        response = await axios.get<FhirBundle>(targetUrl, {
          headers: { Accept: 'application/fhir+json' }
        });
      } else {
        const params: Record<string, string | number> = {
          _count: pageSize,
          _sort: sortBy
        };
        if (searchName.trim()) params.name = searchName.trim();
        if (searchPhone.trim()) params.telecom = searchPhone.trim();

        response = await axios.get<FhirBundle>(`${FHIR_BASE_URL}/Patient`, {
          params,
          headers: { Accept: 'application/fhir+json' }
        });
      }

      const bundle = response.data;
      const entries = bundle.entry || [];

      patients = entries
        .map((entry) => (entry.resource ? mapFhirPatientToRow(entry.resource) : null))
        .filter((row): row is PatientRow => row !== null);

      nextUrl = bundle.link?.find((l) => l.relation === 'next')?.url || null;
      prevUrl =
        bundle.link?.find((l) => l.relation === 'previous' || l.relation === 'prev')?.url ||
        null;
      currentPage = targetPage;
    } catch (err: any) {
      errorMessage =
        err?.response?.data?.issue?.[0]?.diagnostics ||
        err?.message ||
        'Unable to reach the FHIR server. Switch to Demo Mode (Seeded) to continue testing.';
      patients = [];
      nextUrl = null;
      prevUrl = null;
    } finally {
      loading = false;
    }
  }

  async function handleFormSubmit() {
    errorMessage = '';
    statusMessage = '';

    if (!validateForm()) return;

    submitting = true;
    try {
      if (editingPatient) {
        const payload = buildFhirPayload(editingPatient.raw);

        if (mode === 'live') {
          await axios.put(
            `${FHIR_BASE_URL}/Patient/${encodeURIComponent(editingPatient.id)}`,
            payload,
            {
              headers: {
                'Content-Type': 'application/fhir+json',
                Accept: 'application/fhir+json'
              }
            }
          );
          statusMessage = `Updated patient "${firstName.trim()} ${lastName.trim()}" (ID: ${editingPatient.id}).`;
          resetForm();
          await fetchPatients(undefined, currentPage);
        } else {
          demoStore = demoStore.map((p) => (p.id === editingPatient?.id ? payload : p));
          statusMessage = `Updated patient "${firstName.trim()} ${lastName.trim()}" in Demo Mode.`;
          resetForm();
          applyDemoQuery(currentPage);
        }
      } else {
        const payload = buildFhirPayload();

        if (mode === 'live') {
          const res = await axios.post<FhirPatient>(`${FHIR_BASE_URL}/Patient`, payload, {
            headers: {
              'Content-Type': 'application/fhir+json',
              Accept: 'application/fhir+json'
            }
          });
          const createdId = res.data?.id || 'assigned';
          statusMessage = `Created patient "${firstName.trim()} ${lastName.trim()}" (FHIR ID: ${createdId}).`;
          resetForm();
          await fetchPatients(undefined, 1);
        } else {
          const newDemoRecord: FhirPatient = {
            ...payload,
            id: `demo-${Math.floor(1000 + Math.random() * 9000)}`
          };
          demoStore = [newDemoRecord, ...demoStore];
          statusMessage = `Created patient "${firstName.trim()} ${lastName.trim()}" (${newDemoRecord.id}) in Demo Mode.`;
          resetForm();
          applyDemoQuery(1);
        }
      }
    } catch (err: any) {
      errorMessage =
        err?.response?.data?.issue?.[0]?.diagnostics ||
        err?.message ||
        'Failed to save patient record.';
    } finally {
      submitting = false;
    }
  }

  async function handleDeletePatient(row: PatientRow) {
    errorMessage = '';
    statusMessage = '';
    deletingId = row.id;

    try {
      if (mode === 'live') {
        await axios.delete(`${FHIR_BASE_URL}/Patient/${encodeURIComponent(row.id)}`, {
          headers: { Accept: 'application/fhir+json' }
        });

        if (editingPatient?.id === row.id) {
          resetForm();
        }

        statusMessage = `Deleted patient "${row.fullName}" (ID: ${row.id}) from FHIR server.`;

        // If the last row on page > 1 was deleted, step back a page
        const nextTargetPage = patients.length === 1 && currentPage > 1 ? currentPage - 1 : currentPage;
        await fetchPatients(undefined, nextTargetPage);
      } else {
        demoStore = demoStore.filter((p) => p.id !== row.id);
        if (editingPatient?.id === row.id) {
          resetForm();
        }
        statusMessage = `Deleted patient "${row.fullName}" (ID: ${row.id}) in Demo Mode.`;
        applyDemoQuery(currentPage);
      }
    } catch (err: any) {
      const status = err?.response?.status;
      if (mode === 'live' && (status === 403 || status === 405 || status === 412)) {
        errorMessage = `The public FHIR server rejected DELETE for Patient/${row.id} (HTTP ${status}). Switch to Demo Mode (Seeded) to test deletion locally.`;
      } else {
        errorMessage =
          err?.response?.data?.issue?.[0]?.diagnostics ||
          err?.message ||
          `Failed to delete patient ${row.id}.`;
      }
    } finally {
      deletingId = null;
      confirmDeleteId = null;
    }
  }

  function switchMode(nextMode: Mode) {
    if (mode === nextMode) return;
    mode = nextMode;
    statusMessage = '';
    errorMessage = '';
    resetForm();
    fetchPatients(undefined, 1);
  }

  function handleSearch() {
    statusMessage = '';
    fetchPatients(undefined, 1);
  }

  function handleClearSearch() {
    searchName = '';
    searchPhone = '';
    sortBy = 'family,given';
    statusMessage = '';
    fetchPatients(undefined, 1);
  }

  function handleNextPage() {
    if (mode === 'demo') {
      if (hasNextDemo) applyDemoQuery(currentPage + 1);
    } else if (nextUrl) {
      fetchPatients(nextUrl, currentPage + 1);
    }
  }

  function handlePrevPage() {
    if (mode === 'demo') {
      if (hasPrevDemo) applyDemoQuery(currentPage - 1);
    } else if (prevUrl) {
      fetchPatients(prevUrl, Math.max(1, currentPage - 1));
    }
  }

  onMount(() => {
    fetchPatients(undefined, 1);
  });
</script>

<main class="min-h-screen bg-[#faf9f7] px-4 py-10 text-slate-900 sm:px-6 lg:px-8">
  <div class="mx-auto max-w-5xl space-y-6">
    <!-- Header -->
    <header class="text-center space-y-3">
      <div
        class="inline-flex items-center gap-2 rounded-full border border-orange-200 bg-orange-50/70 px-3.5 py-1 text-xs font-medium text-orange-700"
      >
        <span class="h-1.5 w-1.5 rounded-full bg-orange-500"></span>
        HL7 FHIR R4 • Svelte + TypeScript
      </div>

      <h1 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
        Patient Management App
      </h1>
      <p class="text-sm text-slate-600">
        Search, create, update, and delete FHIR
        <code class="rounded bg-slate-100 px-1.5 py-0.5 font-mono text-xs text-slate-800">
          Patient
        </code>
        resources
      </p>

      <!-- Mode Toggle -->
      <div class="flex items-center justify-center gap-2 pt-1">
        <button
          type="button"
          on:click={() => switchMode('live')}
          class="rounded-full px-4 py-1.5 text-xs font-semibold transition {mode === 'live'
            ? 'bg-slate-900 text-white shadow-sm'
            : 'border border-slate-300 bg-white text-slate-700 hover:bg-slate-50'}"
        >
          Live FHIR Endpoint
        </button>
        <button
          type="button"
          on:click={() => switchMode('demo')}
          class="rounded-full px-4 py-1.5 text-xs font-semibold transition {mode === 'demo'
            ? 'bg-slate-900 text-white shadow-sm'
            : 'border border-slate-300 bg-white text-slate-700 hover:bg-slate-50'}"
        >
          Demo Mode (Seeded)
        </button>
      </div>
    </header>

    <!-- Status / Error Banners -->
    {#if statusMessage}
      <div
        class="flex items-center justify-between rounded-xl border border-emerald-200 bg-emerald-50 px-4 py-3 text-sm text-emerald-800"
      >
        <span>{statusMessage}</span>
        <button
          type="button"
          class="text-xs font-semibold text-emerald-700 hover:underline"
          on:click={() => (statusMessage = '')}
        >
          Dismiss
        </button>
      </div>
    {/if}

    {#if errorMessage}
      <div
        class="flex items-center justify-between rounded-xl border border-red-200 bg-red-50 px-4 py-3 text-sm text-red-800"
      >
        <span>{errorMessage}</span>
        <button
          type="button"
          class="text-xs font-semibold text-red-700 hover:underline"
          on:click={() => (errorMessage = '')}
        >
          Dismiss
        </button>
      </div>
    {/if}

    <!-- Create / Update Patient Form Card -->
    <section
      class="overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-sm"
    >
      <div class="h-1.5 w-full {editingPatient ? 'bg-amber-500' : 'bg-[#f04e00]'}"></div>
      <div class="p-6">
        <div class="mb-4 flex items-center justify-between">
          <div>
            <h2 class="text-lg font-bold text-slate-900">
              {editingPatient ? `Update Patient (${editingPatient.fullName})` : 'Create New Patient'}
            </h2>
            {#if editingPatient}
              <p class="text-xs text-slate-500">
                Editing FHIR Resource ID:
                <span class="font-mono text-slate-700">{editingPatient.id}</span>
              </p>
            {/if}
          </div>

          {#if editingPatient}
            <button
              type="button"
              on:click={resetForm}
              class="rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-xs font-semibold text-slate-700 hover:bg-slate-50"
            >
              Cancel Edit
            </button>
          {/if}
        </div>

        <form on:submit|preventDefault={handleFormSubmit} class="space-y-4" novalidate>
          <div class="grid grid-cols-1 gap-4 sm:grid-cols-2">
            <!-- First Name -->
            <div>
              <label for="firstName" class="mb-1 block text-xs font-semibold text-slate-700">
                First Name <span class="text-red-500">*</span>
              </label>
              <input
                id="firstName"
                type="text"
                bind:value={firstName}
                placeholder="e.g., Jordan"
                class="w-full rounded-lg border px-3 py-2 text-sm outline-none transition focus:ring-2 {formErrors.firstName
                  ? 'border-red-400 focus:ring-red-200'
                  : 'border-slate-300 focus:border-orange-500 focus:ring-orange-100'}"
              />
              {#if formErrors.firstName}
                <p class="mt-1 text-xs text-red-600">{formErrors.firstName}</p>
              {/if}
            </div>

            <!-- Last Name -->
            <div>
              <label for="lastName" class="mb-1 block text-xs font-semibold text-slate-700">
                Last Name <span class="text-red-500">*</span>
              </label>
              <input
                id="lastName"
                type="text"
                bind:value={lastName}
                placeholder="e.g., Alvarez"
                class="w-full rounded-lg border px-3 py-2 text-sm outline-none transition focus:ring-2 {formErrors.lastName
                  ? 'border-red-400 focus:ring-red-200'
                  : 'border-slate-300 focus:border-orange-500 focus:ring-orange-100'}"
              />
              {#if formErrors.lastName}
                <p class="mt-1 text-xs text-red-600">{formErrors.lastName}</p>
              {/if}
            </div>

            <!-- Gender -->
            <div>
              <label for="gender" class="mb-1 block text-xs font-semibold text-slate-700">
                Gender <span class="text-red-500">*</span>
              </label>
              <select
                id="gender"
                bind:value={gender}
                class="w-full rounded-lg border bg-white px-3 py-2 text-sm outline-none transition focus:ring-2 {formErrors.gender
                  ? 'border-red-400 focus:ring-red-200'
                  : 'border-slate-300 focus:border-orange-500 focus:ring-orange-100'}"
              >
                <option value="">Select gender...</option>
                <option value="female">Female</option>
                <option value="male">Male</option>
                <option value="other">Other</option>
                <option value="unknown">Unknown</option>
              </select>
              {#if formErrors.gender}
                <p class="mt-1 text-xs text-red-600">{formErrors.gender}</p>
              {/if}
            </div>

            <!-- Date of Birth -->
            <div>
              <label for="birthDate" class="mb-1 block text-xs font-semibold text-slate-700">
                Date of Birth <span class="text-red-500">*</span>
              </label>
              <input
                id="birthDate"
                type="date"
                bind:value={birthDate}
                class="w-full rounded-lg border px-3 py-2 text-sm outline-none transition focus:ring-2 {formErrors.birthDate
                  ? 'border-red-400 focus:ring-red-200'
                  : 'border-slate-300 focus:border-orange-500 focus:ring-orange-100'}"
              />
              {#if formErrors.birthDate}
                <p class="mt-1 text-xs text-red-600">{formErrors.birthDate}</p>
              {/if}
            </div>
          </div>

          <!-- Phone Number -->
          <div>
            <label for="phone" class="mb-1 block text-xs font-semibold text-slate-700">
              Phone Number <span class="text-red-500">*</span>
            </label>
            <input
              id="phone"
              type="tel"
              bind:value={phone}
              placeholder="e.g., +1-555-0192"
              class="w-full rounded-lg border px-3 py-2 text-sm outline-none transition focus:ring-2 {formErrors.phone
                ? 'border-red-400 focus:ring-red-200'
                : 'border-slate-300 focus:border-orange-500 focus:ring-orange-100'}"
            />
            {#if formErrors.phone}
              <p class="mt-1 text-xs text-red-600">{formErrors.phone}</p>
            {/if}
          </div>

          <div class="flex items-center gap-3 pt-1">
            <button
              type="submit"
              disabled={submitting}
              class="rounded-lg px-5 py-2.5 text-xs font-semibold text-white shadow-sm transition disabled:opacity-60 {editingPatient
                ? 'bg-amber-600 hover:bg-amber-700'
                : 'bg-[#f04e00] hover:bg-[#d94600]'}"
            >
              {#if submitting}
                {editingPatient ? 'Updating Patient...' : 'Creating Patient...'}
              {:else}
                {editingPatient ? 'Save Changes' : 'Create Patient'}
              {/if}
            </button>

            {#if editingPatient}
              <button
                type="button"
                on:click={resetForm}
                class="rounded-lg border border-slate-300 bg-white px-4 py-2.5 text-xs font-semibold text-slate-700 hover:bg-slate-50"
              >
                Cancel
              </button>
            {/if}
          </div>
        </form>
      </div>
    </section>

    <!-- Search, Sort & Pagination Controls -->
    <section class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm space-y-4">
      <form
        on:submit|preventDefault={handleSearch}
        class="grid grid-cols-1 gap-3 sm:grid-cols-12 sm:items-end"
      >
        <div class="sm:col-span-5">
          <label for="searchName" class="mb-1 block text-xs font-semibold text-slate-700">
            Search by Name
          </label>
          <input
            id="searchName"
            type="text"
            bind:value={searchName}
            placeholder="First or last name..."
            class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm outline-none focus:border-orange-500 focus:ring-2 focus:ring-orange-100"
          />
        </div>

        <div class="sm:col-span-4">
          <label for="searchPhone" class="mb-1 block text-xs font-semibold text-slate-700">
            Search by Phone Number
          </label>
          <input
            id="searchPhone"
            type="text"
            bind:value={searchPhone}
            placeholder="Phone number..."
            class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm outline-none focus:border-orange-500 focus:ring-2 focus:ring-orange-100"
          />
        </div>

        <div class="flex gap-2 sm:col-span-3">
          <button
            type="submit"
            class="flex-1 rounded-lg bg-[#f04e00] px-4 py-2 text-xs font-semibold text-white hover:bg-[#d94600]"
          >
            Search
          </button>
          <button
            type="button"
            on:click={handleClearSearch}
            class="rounded-lg border border-slate-300 bg-white px-3.5 py-2 text-xs font-semibold text-slate-700 hover:bg-slate-50"
          >
            Clear
          </button>
        </div>
      </form>

      <div
        class="flex flex-wrap items-center justify-between gap-3 border-t border-slate-100 pt-3 text-xs text-slate-600"
      >
        <div class="flex flex-wrap items-center gap-4">
          <div class="flex items-center gap-2">
            <label for="sortBy" class="font-medium text-slate-600">Sort By (_sort):</label>
            <select
              id="sortBy"
              bind:value={sortBy}
              on:change={() => fetchPatients(undefined, 1)}
              class="rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-medium text-slate-800"
            >
              <option value="family,given">Name (A–Z ↑)</option>
              <option value="-family,-given">Name (Z–A ↓)</option>
              <option value="birthdate">Date of Birth (Oldest ↑)</option>
              <option value="-birthdate">Date of Birth (Youngest ↓)</option>
            </select>
          </div>

          <div class="flex items-center gap-2">
            <label for="pageSize" class="font-medium text-slate-600">FHIR _count:</label>
            <select
              id="pageSize"
              bind:value={pageSize}
              on:change={() => fetchPatients(undefined, 1)}
              class="rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-medium text-slate-800"
            >
              <option value={10}>10</option>
              <option value={25}>25</option>
              <option value={50}>50</option>
            </select>
          </div>
        </div>

        <div class="flex items-center gap-2">
          <span class="pr-1 font-medium text-slate-600">Page {currentPage}</span>
          <button
            type="button"
            disabled={loading || (mode === 'demo' ? !hasPrevDemo : !prevUrl)}
            on:click={handlePrevPage}
            class="rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-xs font-semibold text-slate-700 hover:bg-slate-50 disabled:cursor-not-allowed disabled:opacity-40"
          >
            Previous
          </button>
          <button
            type="button"
            disabled={loading || (mode === 'demo' ? !hasNextDemo : !nextUrl)}
            on:click={handleNextPage}
            class="rounded-lg bg-slate-900 px-3.5 py-1.5 text-xs font-semibold text-white hover:bg-slate-800 disabled:cursor-not-allowed disabled:opacity-40"
          >
            Next
          </button>
        </div>
      </div>
    </section>

    <!-- Results Summary & FHIR Query Badge -->
    <div class="flex items-center justify-between px-1 text-xs text-slate-600">
      <div>
        Showing <span class="font-bold text-slate-900">{patients.length}</span>
        {patients.length === 1 ? 'patient' : 'patients'}
        <span class="ml-1 text-slate-400">
          ({mode === 'live' ? 'HAPI FHIR R4' : 'Seeded Demo Store'})
        </span>
      </div>

      <div class="rounded-full border border-slate-200 bg-white px-3 py-1 font-mono text-[11px]">
        _sort= <span class="font-semibold text-orange-600">{sortBy}</span>
      </div>
    </div>

    <!-- Patients Directory Table -->
    <section class="overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-sm">
      <div class="overflow-x-auto">
        <table class="w-full border-collapse text-left text-sm">
          <thead>
            <tr
              class="border-b border-slate-200 bg-slate-50/80 text-[11px] font-bold tracking-wider text-slate-500 uppercase"
            >
              <th class="px-4 py-3.5">Patient ID</th>
              <th class="px-4 py-3.5">First & Last Name</th>
              <th class="px-4 py-3.5">Gender</th>
              <th class="px-4 py-3.5">Date of Birth</th>
              <th class="px-4 py-3.5">Phone</th>
              <th class="px-4 py-3.5 text-right">Actions</th>
            </tr>
          </thead>

          <tbody class="divide-y divide-slate-100">
            {#if loading}
              <tr>
                <td colspan="6" class="px-4 py-10 text-center text-sm text-slate-500">
                  Loading FHIR Patient resources...
                </td>
              </tr>
            {:else if patients.length === 0}
              <tr>
                <td colspan="6" class="px-4 py-10 text-center text-sm text-slate-500">
                  No matching patients found. Try clearing your search filters or creating a new patient.
                </td>
              </tr>
            {:else}
              {#each patients as patient (patient.id)}
                <tr
                  class="transition hover:bg-slate-50/70 {editingPatient?.id === patient.id
                    ? 'bg-amber-50/60'
                    : ''}"
                >
                  <td
                    class="max-w-35[140px] truncate px-4 py-3.5 font-mono text-xs text-slate-500"
                    title={patient.id}
                  >
                    {patient.id}
                  </td>
                  <td class="px-4 py-3.5 font-semibold text-slate-900">
                    {patient.fullName}
                  </td>
                  <td class="px-4 py-3.5">
                    <span
                      class="inline-flex rounded-md border border-slate-200 bg-slate-100 px-2 py-0.5 text-xs font-medium text-slate-700"
                    >
                      {patient.gender}
                    </span>
                  </td>
                  <td class="px-4 py-3.5 text-slate-700">{patient.birthDate}</td>
                  <td class="px-4 py-3.5 text-slate-700">{patient.phone}</td>
                  <td class="px-4 py-3.5 text-right whitespace-nowrap">
                    <div class="inline-flex items-center gap-2">
                      <button
                        type="button"
                        on:click={() => startEditPatient(patient)}
                        class="rounded-lg border border-slate-300 bg-white px-3 py-1 text-xs font-semibold text-slate-700 transition hover:bg-slate-50"
                      >
                        Edit
                      </button>

                      {#if confirmDeleteId === patient.id}
                        <button
                          type="button"
                          disabled={deletingId === patient.id}
                          on:click={() => handleDeletePatient(patient)}
                          class="rounded-lg bg-red-600 px-2.5 py-1 text-xs font-semibold text-white transition hover:bg-red-700 disabled:opacity-50"
                        >
                          {deletingId === patient.id ? 'Deleting...' : 'Confirm'}
                        </button>
                        <button
                          type="button"
                          disabled={deletingId === patient.id}
                          on:click={() => (confirmDeleteId = null)}
                          class="rounded-lg border border-slate-300 bg-white px-2.5 py-1 text-xs font-semibold text-slate-600 hover:bg-slate-50 disabled:opacity-50"
                        >
                          Cancel
                        </button>
                      {:else}
                        <button
                          type="button"
                          disabled={deletingId === patient.id}
                          on:click={() => (confirmDeleteId = patient.id)}
                          class="rounded-lg border border-red-200 bg-red-50 px-2.5 py-1 text-xs font-semibold text-red-700 transition hover:bg-red-100 disabled:opacity-50"
                        >
                          Delete
                        </button>
                      {/if}
                    </div>
                  </td>
                </tr>
              {/each}
            {/if}
          </tbody>
        </table>
      </div>
    </section>
  </div>
</main>