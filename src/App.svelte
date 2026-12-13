<script lang="ts">
  import { onMount, tick } from 'svelte';
  import axios, { type AxiosResponse } from 'axios';

  // Minimal FHIR R4 resource & search bundle interfaces used by this view
  interface HumanName {
    use?: string;
    family?: string;
    given?: string[];
    text?: string;
  }

  interface ContactPoint {
    system?: string;
    value?: string;
    use?: string;
  }

  interface FhirPatient {
    resourceType: 'Patient';
    id?: string;
    name?: HumanName[];
    gender?: string;
    birthDate?: string;
    telecom?: ContactPoint[];
    [key: string]: unknown;
  }

  interface FhirBundleLink {
    relation: string;
    url: string;
  }

  interface FhirBundleEntry {
    resource?: FhirPatient;
  }

  interface FhirBundle {
    link?: FhirBundleLink[];
    entry?: FhirBundleEntry[];
  }

  interface FhirIssue {
    severity?: string;
    code?: string;
    diagnostics?: string;
    details?: { text?: string };
  }

  interface FhirOperationOutcome {
    resourceType?: string;
    issue?: FhirIssue[];
  }

  type SortOption =
    | 'family,given'
    | '-family,-given'
    | '-_lastUpdated'
    | 'birthdate'
    | '-birthdate';

  const fhirBaseUrl =
    import.meta.env.VITE_FHIR_BASE_URL?.trim() || 'https://hapi.fhir.org/baseR4';
  const targetRows = 10; // Desired visible rows per page after client-side noise filtering
  const maxPagesPerStep = 20; // Safety cap to avoid excessive network loops on noisy sandbox pages
  const demoStorageKey = 'patient_management_app_demo_fhir_v1';

  const seededDemoPatients: FhirPatient[] = [
    {
      resourceType: 'Patient',
      id: '101',
      name: [{ use: 'official', family: 'Alvarez', given: ['Jordan'], text: 'Jordan Alvarez' }],
      gender: 'female',
      birthDate: '1988-04-19',
      telecom: [{ system: 'phone', value: '+1-555-0142', use: 'mobile' }],
    },
    {
      resourceType: 'Patient',
      id: '102',
      name: [{ use: 'official', family: 'Bennett', given: ['Maya'], text: 'Maya Bennett' }],
      gender: 'female',
      birthDate: '1994-11-03',
      telecom: [{ system: 'phone', value: '+1-555-0188', use: 'mobile' }],
    },
    {
      resourceType: 'Patient',
      id: '103',
      name: [{ use: 'official', family: 'Chen', given: ['David'], text: 'David Chen' }],
      gender: 'male',
      birthDate: '1976-08-27',
      telecom: [{ system: 'phone', value: '+1-555-0129', use: 'home' }],
    },
    {
      resourceType: 'Patient',
      id: '104',
      name: [{ use: 'official', family: 'Diallo', given: ['Amadou'], text: 'Amadou Diallo' }],
      gender: 'male',
      birthDate: '1982-02-14',
      telecom: [{ system: 'phone', value: '+1-555-0164', use: 'mobile' }],
    },
    {
      resourceType: 'Patient',
      id: '105',
      name: [{ use: 'official', family: 'Foster', given: ['Elena'], text: 'Elena Foster' }],
      gender: 'female',
      birthDate: '1969-06-09',
    },
    {
      resourceType: 'Patient',
      id: '106',
      name: [{ use: 'official', family: 'Garcia', given: ['Carlos'], text: 'Carlos Garcia' }],
      gender: 'male',
      birthDate: '2001-01-22',
      telecom: [{ system: 'phone', value: '+1-555-0191', use: 'mobile' }],
    },
    {
      resourceType: 'Patient',
      id: '107',
      name: [{ use: 'official', family: 'Hayes', given: ['Hannah'], text: 'Hannah Hayes' }],
      gender: 'female',
      birthDate: '1991-09-12',
      telecom: [{ system: 'phone', value: '+1-555-0137', use: 'mobile' }],
    },
    {
      resourceType: 'Patient',
      id: '108',
      name: [{ use: 'official', family: 'Kowalski', given: ['Tomasz'], text: 'Tomasz Kowalski' }],
      gender: 'male',
      birthDate: '1985-12-05',
      telecom: [{ system: 'phone', value: '+1-555-0175', use: 'work' }],
    },
    {
      resourceType: 'Patient',
      id: '109',
      name: [{ use: 'official', family: 'Lin', given: ['Sophia'], text: 'Sophia Lin' }],
      gender: 'female',
      birthDate: '1998-03-30',
      telecom: [{ system: 'phone', value: '+1-555-0153', use: 'mobile' }],
    },
    {
      resourceType: 'Patient',
      id: '110',
      name: [{ use: 'official', family: 'Morgan', given: ['Sam'], text: 'Sam Morgan' }],
      gender: 'other',
      birthDate: '1990-07-17',
      telecom: [{ system: 'phone', value: '+1-555-0118', use: 'mobile' }],
    },
    {
      resourceType: 'Patient',
      id: '111',
      name: [{ use: 'official', family: 'Patel', given: ['Priya'], text: 'Priya Patel' }],
      gender: 'female',
      birthDate: '1987-05-24',
      telecom: [{ system: 'phone', value: '+1-555-0196', use: 'mobile' }],
    },
    {
      resourceType: 'Patient',
      id: '112',
      name: [{ use: 'official', family: 'Sullivan', given: ['Owen'], text: 'Owen Sullivan' }],
      gender: 'male',
      birthDate: '1973-10-11',
      telecom: [{ system: 'phone', value: '+1-555-0149', use: 'home' }],
    },
  ];

  let formSectionEl: HTMLElement | null = null;
  let loadSeq = 0; // Monotonic counter to ignore stale responses from older requests

  // Demo fallback state for reliable recruiter walkthroughs in hosted environments
  let useDemoMode = false;
  let autoFallbackActive = false;
  let demoStore: FhirPatient[] = [];

  // Patient list, sorting, and pagination state
  let patients: FhirPatient[] = [];
  let sortBy: SortOption = 'family,given';
  let pageSize = 25;
  let nextUrl: string | null = null;
  let prevUrl: string | null = null;
  let demoOffset = 0;
  let pageNumber = 1;
  let loading = false;
  let statusMessage = '';
  let errorMessage = '';

  // Draft input values vs. submitted search query values
  let searchName = '';
  let searchPhone = '';
  let activeSearchName = '';
  let activeSearchPhone = '';

  // Create/Edit form state
  let editingPatient: FhirPatient | null = null;
  let hadPhoneOnLoad = false; // Tracks whether an existing record originally had a phone entry
  let givenName = '';
  let familyName = '';
  let gender = '';
  let birthDate = '';
  let phone = '';
  let formErrors: Record<string, string> = {};
  let saving = false;

  $: hasActiveSearch = Boolean(activeSearchName || activeSearchPhone);

  function cloneSeededPatients(): FhirPatient[] {
    return seededDemoPatients.map((p) => ({
      ...p,
      name: p.name?.map((n) => ({ ...n, given: n.given ? [...n.given] : undefined })),
      telecom: p.telecom?.map((t) => ({ ...t })),
    }));
  }

  function loadDemoStore(): FhirPatient[] {
    try {
      const raw = localStorage.getItem(demoStorageKey);
      if (raw) {
        const parsed = JSON.parse(raw) as FhirPatient[];
        if (Array.isArray(parsed) && parsed.length > 0) {
          return parsed;
        }
      }
    } catch {
      // Ignore storage access errors and fall back to seeded records
    }
    const fresh = cloneSeededPatients();
    saveDemoStore(fresh);
    return fresh;
  }

  function saveDemoStore(records: FhirPatient[]): void {
    try {
      localStorage.setItem(demoStorageKey, JSON.stringify(records));
    } catch {
      // Ignore storage quota or privacy mode restrictions
    }
  }

  function resetDemoRecords(): void {
    demoStore = cloneSeededPatients();
    saveDemoStore(demoStore);
    demoOffset = 0;
    statusMessage = 'Demo dataset reset to 12 sample FHIR R4 patients.';
    errorMessage = '';
    loadPatients('reset');
  }

  function setDataMode(demo: boolean, fromFallback = false): void {
    useDemoMode = demo;
    autoFallbackActive = demo && fromFallback;
    if (demo) {
      demoStore = loadDemoStore();
    } else {
      autoFallbackActive = false;
    }
    demoOffset = 0;
    nextUrl = null;
    prevUrl = null;
    loadPatients('reset');
  }

  // Format today's date in local time (YYYY-MM-DD) so late-evening UTC rollover doesn't allow tomorrow
  function getLocalTodayIso(): string {
    const now = new Date();
    const year = now.getFullYear();
    const month = String(now.getMonth() + 1).padStart(2, '0');
    const day = String(now.getDate()).padStart(2, '0');
    return `${year}-${month}-${day}`;
  }

  // Extract given/first and family/last name, falling back to `name[0].text` when structured parts are missing
  function getFirstAndLastName(patient: FhirPatient): { first: string; last: string } {
    const primary = patient.name?.[0];
    let first = primary?.given?.[0]?.trim() ?? '';
    let last = primary?.family?.trim() ?? '';

    if ((!first || !last) && primary?.text?.trim()) {
      const parts = primary.text.trim().split(/\s+/);
      if (parts.length >= 2) {
        first = first || parts[0];
        last = last || parts.slice(1).join(' ');
      }
    }

    return { first, last };
  }

  function formatFirstLast(patient: FhirPatient): string {
    const { first, last } = getFirstAndLastName(patient);
    return `${first} ${last}`.trim();
  }

  function extractPhone(patient: FhirPatient): string {
    const phoneEntry = patient.telecom?.find((t) => t.system === 'phone');
    return phoneEntry?.value?.trim() ?? '';
  }

  // Extract FHIR OperationOutcome diagnostics when available, falling back to HTTP/network error text
  function formatFhirError(err: unknown, fallbackPrefix: string): string {
    if (!axios.isAxiosError(err)) {
      return `${fallbackPrefix}: unexpected error.`;
    }

    if (!err.response) {
      return `${fallbackPrefix}: network error (${err.message}).`;
    }

    const status = err.response.status;
    const data = err.response.data as FhirOperationOutcome | string | undefined;

    let serverDetail = '';
    if (data && typeof data === 'object' && Array.isArray(data.issue)) {
      serverDetail = data.issue
        .map((issue) => issue.diagnostics || issue.details?.text || issue.code)
        .filter((msg): msg is string => Boolean(msg))
        .join(' | ');
    } else if (typeof data === 'string' && data.trim()) {
      serverDetail = data.trim().slice(0, 200);
    }

    return serverDetail
      ? `${fallbackPrefix} (HTTP ${status}): ${serverDetail}`
      : `${fallbackPrefix} (HTTP ${status}): ${err.message}`;
  }

  // Filter out blank, numeric, or synthetic/test entries from the public sandbox
  function isExcludedTestOrBlank(patient: FhirPatient, strictSearch = false): boolean {
    const { first, last } = getFirstAndLastName(patient);

    if (!first || !last) return true;

    const fullName = `${first} ${last}`.trim();
    const rawName = `${fullName} ${patient.name?.[0]?.text ?? ''}`.trim();
    const lowerName = rawName.toLowerCase();

    const letterCount = (fullName.match(/\p{L}/gu) ?? []).length;
    if (letterCount < 2) return true;

    const syntheticOrTestPatterns = [
      /synthetic/,
      /same-state/,
      /test/,
      /perftest/,
      /testgiven/,
      /testfamily/,
      /oic-given/,
      /oic-family/,
      /pilottest/,
      /medassist/,
      /\bdummy\b/,
      /\bfake\b/,
      /\bsample\b/,
      /\bmock\b/,
      /\d{4}-\d{2}-\d{2}t\d{2}/,
    ];

    if (syntheticOrTestPatterns.some((pattern) => pattern.test(lowerName))) {
      return true;
    }

    // Relax token shape rules during an explicit search so valid matching records aren't hidden
    if (strictSearch) {
      return false;
    }

    const nameParts = fullName.split(/\s+/);
    return nameParts.some((part) => {
      const cleaned = part.replace(/^[^a-zA-Z\p{L}]+|[^a-zA-Z\p{L}]+$/gu, '');
      const hasDigits = /\d/.test(part);
      const tooShort = cleaned.length < 2;
      const tooManyHyphens = (part.match(/-/g)?.length ?? 0) >= 2;
      return hasDigits || tooShort || tooManyHyphens;
    });
  }

  function extractBundleLinks(bundle: FhirBundle): {
    next: string | null;
    previous: string | null;
  } {
    const links = bundle.link ?? [];
    const next = links.find((l: FhirBundleLink) => l.relation === 'next')?.url ?? null;
    const previous =
      links.find((l: FhirBundleLink) => l.relation === 'previous')?.url ?? null;
    return { next, previous };
  }

  function loadPatientsFromDemo(mode: 'reset' | 'next' | 'prev'): void {
    const isExplicitSearch = Boolean(activeSearchName || activeSearchPhone);
    const nameNeedle = activeSearchName.toLowerCase();
    const phoneDigitsNeedle = activeSearchPhone.replace(/\D/g, '');
    const phoneRawNeedle = activeSearchPhone.toLowerCase();

    const filtered = demoStore.filter((patient) => {
      if (isExcludedTestOrBlank(patient, isExplicitSearch)) return false;

      if (nameNeedle) {
        const full = formatFirstLast(patient).toLowerCase();
        if (!full.includes(nameNeedle)) return false;
      }

      if (phoneRawNeedle) {
        const rawPhone = extractPhone(patient);
        const rawLower = rawPhone.toLowerCase();
        const digits = rawPhone.replace(/\D/g, '');
        const matchesDigits = phoneDigitsNeedle ? digits.includes(phoneDigitsNeedle) : false;
        if (!rawLower.includes(phoneRawNeedle) && !matchesDigits) return false;
      }

      return true;
    });

    const sorted = [...filtered].sort((a, b) => {
      const nameA = formatFirstLast(a).toLowerCase();
      const nameB = formatFirstLast(b).toLowerCase();
      const dobA = a.birthDate ?? '';
      const dobB = b.birthDate ?? '';
      const idA = Number(a.id ?? 0);
      const idB = Number(b.id ?? 0);

      switch (sortBy) {
        case '-family,-given':
          return nameB.localeCompare(nameA);
        case 'birthdate':
          return dobA.localeCompare(dobB);
        case '-birthdate':
          return dobB.localeCompare(dobA);
        case '-_lastUpdated':
          return idB - idA;
        case 'family,given':
        default:
          return nameA.localeCompare(nameB);
      }
    });

    const step = Math.min(targetRows, pageSize);

    if (mode === 'reset') {
      demoOffset = 0;
      pageNumber = 1;
    } else if (mode === 'next') {
      if (demoOffset + step < sorted.length) {
        demoOffset += step;
        pageNumber += 1;
      }
    } else if (mode === 'prev') {
      if (demoOffset > 0) {
        demoOffset = Math.max(0, demoOffset - step);
        pageNumber = Math.max(1, pageNumber - 1);
      }
    }

    patients = sorted.slice(demoOffset, demoOffset + step);
    prevUrl = demoOffset > 0 ? 'demo://prev' : null;
    nextUrl = demoOffset + step < sorted.length ? 'demo://next' : null;
  }

  // Fetch filtered patients using FHIR bundle `next`/`previous` links until `targetRows` is reached
  async function loadPatients(mode: 'reset' | 'next' | 'prev' = 'reset') {
    const currentSeq = ++loadSeq;
    loading = true;
    errorMessage = '';

    if (useDemoMode) {
      loadPatientsFromDemo(mode);
      loading = false;
      return;
    }

    try {
      const collected: FhirPatient[] = [];
      let stepsTaken = 0;

      let currentUrl: string | null = `${fhirBaseUrl}/Patient`;
      let currentParams: Record<string, string | number | boolean> | undefined = {
        _count: pageSize,
        _sort: sortBy,
        'name:missing': false,
        ...(activeSearchName ? { name: activeSearchName } : {}),
        ...(activeSearchPhone ? { telecom: activeSearchPhone } : {}),
      };

      let initialNext: string | null = null;
      let initialPrev: string | null = null;
      let latestNext: string | null = null;
      let latestPrev: string | null = null;

      if (mode === 'next') {
        if (!nextUrl) {
          if (currentSeq === loadSeq) loading = false;
          return;
        }
        currentUrl = nextUrl;
        currentParams = undefined;
      } else if (mode === 'prev') {
        if (!prevUrl) {
          if (currentSeq === loadSeq) loading = false;
          return;
        }
        currentUrl = prevUrl;
        currentParams = undefined;
      } else {
        pageNumber = 1;
      }

      const isExplicitSearch = Boolean(activeSearchName || activeSearchPhone);

      while (currentUrl && collected.length < targetRows && stepsTaken < maxPagesPerStep) {
        let response: AxiosResponse<FhirBundle>;

        if (currentParams) {
          response = await axios.get<FhirBundle>(currentUrl, {
            params: currentParams,
            headers: { 'Cache-Control': 'no-cache' },
            timeout: 12000,
          });
        } else {
          response = await axios.get<FhirBundle>(currentUrl, {
            headers: { 'Cache-Control': 'no-cache' },
            timeout: 12000,
          });
        }

        // Abort if a newer sort, search, or page change superseded this request
        if (currentSeq !== loadSeq) return;

        stepsTaken += 1;
        const bundleLinks = extractBundleLinks(response.data);

        if (stepsTaken === 1) {
          initialNext = bundleLinks.next;
          initialPrev = bundleLinks.previous;
        }
        latestNext = bundleLinks.next;
        latestPrev = bundleLinks.previous;

        const entries = response.data.entry ?? [];
        for (const entry of entries) {
          const resource = entry.resource;
          if (!resource) continue;
          if (isExcludedTestOrBlank(resource, isExplicitSearch)) continue;

          if (!collected.some((item) => item.id && item.id === resource.id)) {
            collected.push(resource);
          }
          if (collected.length >= targetRows) break;
        }

        if (collected.length < targetRows) {
          currentUrl = mode === 'prev' ? bundleLinks.previous : bundleLinks.next;
          currentParams = undefined;
        } else {
          break;
        }
      }

      if (currentSeq !== loadSeq) return;

      if (mode === 'next') {
        pageNumber += 1;
        nextUrl = latestNext;
        prevUrl = initialPrev;
      } else if (mode === 'prev') {
        pageNumber = Math.max(1, pageNumber - 1);
        nextUrl = initialNext;
        prevUrl = latestPrev;
      } else {
        nextUrl = latestNext;
        prevUrl = initialPrev;
      }

      patients = collected;
    } catch (err: unknown) {
      if (currentSeq === loadSeq) {
        const shouldFallback =
          !axios.isAxiosError(err) ||
          !err.response ||
          err.response.status >= 500 ||
          err.code === 'ECONNABORTED';

        if (shouldFallback) {
          useDemoMode = true;
          autoFallbackActive = true;
          demoStore = loadDemoStore();
          loadPatientsFromDemo(mode);
        } else {
          errorMessage = formatFhirError(err, 'Failed to load patients');
        }
      }
    } finally {
      if (currentSeq === loadSeq) {
        loading = false;
      }
    }
  }

  function applySort(nextSort: SortOption) {
    if (sortBy === nextSort) return;
    sortBy = nextSort;
    statusMessage = '';
    nextUrl = null;
    prevUrl = null;
    loadPatients('reset');
  }

  function toggleNameSort() {
    applySort(sortBy === 'family,given' ? '-family,-given' : 'family,given');
  }

  function toggleBirthDateSort() {
    applySort(sortBy === 'birthdate' ? '-birthdate' : 'birthdate');
  }

  function getNameSortArrow(): string {
    if (sortBy === 'family,given') return '↑';
    if (sortBy === '-family,-given') return '↓';
    return '↕';
  }

  function getBirthDateSortArrow(): string {
    if (sortBy === 'birthdate') return '↑';
    if (sortBy === '-birthdate') return '↓';
    return '↕';
  }

  function handleSortOrSizeChange() {
    statusMessage = '';
    nextUrl = null;
    prevUrl = null;
    loadPatients('reset');
  }

  function handleSearchSubmit(event: Event) {
    event.preventDefault();
    activeSearchName = searchName.trim();
    activeSearchPhone = searchPhone.trim();
    statusMessage = '';
    nextUrl = null;
    prevUrl = null;
    loadPatients('reset');
  }

  function clearSearch() {
    searchName = '';
    searchPhone = '';
    activeSearchName = '';
    activeSearchPhone = '';
    statusMessage = '';
    nextUrl = null;
    prevUrl = null;
    loadPatients('reset');
  }

  // Populate the form for editing and scroll it into view
  async function startEdit(patient: FhirPatient) {
    editingPatient = patient;
    formErrors = {};
    statusMessage = '';
    errorMessage = '';

    const { first, last } = getFirstAndLastName(patient);
    const existingPhone = extractPhone(patient);

    givenName = first;
    familyName = last;
    gender = patient.gender ?? '';
    // Normalize ISO timestamps (e.g., "...Z") to YYYY-MM-DD for <input type="date">
    birthDate = patient.birthDate?.slice(0, 10) ?? '';
    phone = existingPhone;
    hadPhoneOnLoad = Boolean(existingPhone);

    await tick();
    formSectionEl?.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
  }

  function resetForm() {
    editingPatient = null;
    hadPhoneOnLoad = false;
    givenName = '';
    familyName = '';
    gender = '';
    birthDate = '';
    phone = '';
    formErrors = {};
  }

  function handleKeydown(event: KeyboardEvent) {
    if (event.key === 'Escape' && editingPatient && !saving) {
      resetForm();
    }
  }

  // Validate required fields, non-future birth date, and conditional phone requirements
  function validateForm(): boolean {
    const errors: Record<string, string> = {};
    const todayIso = getLocalTodayIso();
    const isEditing = Boolean(editingPatient?.id);

    if (!givenName.trim()) {
      errors.givenName = 'First (given) name is required.';
    }
    if (!familyName.trim()) {
      errors.familyName = 'Last (family) name is required.';
    }
    if (!['male', 'female', 'other', 'unknown'].includes(gender)) {
      errors.gender = 'Please select a valid gender.';
    }
    if (!birthDate) {
      errors.birthDate = 'Date of birth is required.';
    } else if (!/^\d{4}-\d{2}-\d{2}$/.test(birthDate) || birthDate > todayIso) {
      errors.birthDate = 'Enter a valid past or current date (YYYY-MM-DD).';
    }

    const trimmedPhone = phone.trim();
    const digitsOnly = trimmedPhone.replace(/\D/g, '');
    // Phone is required on create, or on edit if the patient already had a phone number
    const phoneRequired = !isEditing || hadPhoneOnLoad;

    if (!trimmedPhone && phoneRequired) {
      errors.phone = 'Phone number is required.';
    } else if (trimmedPhone && (digitsOnly.length < 7 || digitsOnly.length > 15)) {
      errors.phone = 'Enter a valid phone number (7–15 digits).';
    }

    formErrors = errors;
    return Object.keys(errors).length === 0;
  }

  // Construct the FHIR Patient payload while preserving extra names/telecom entries on update
  function buildPatientPayload(): FhirPatient {
    const first = givenName.trim();
    const last = familyName.trim();
    const trimmedPhone = phone.trim();

    const updatedName: HumanName = {
      ...(editingPatient?.name?.[0] ?? { use: 'official' }),
      given: [first],
      family: last,
      text: `${first} ${last}`.trim(),
    };

    const remainingName = editingPatient?.name?.slice(1) ?? [];
    const otherTelecom =
      editingPatient?.telecom?.filter((t) => t.system !== 'phone') ?? [];
    const existingPhoneEntry = editingPatient?.telecom?.find(
      (t) => t.system === 'phone'
    );

    const updatedTelecom: ContactPoint[] = [...otherTelecom];
    if (trimmedPhone) {
      updatedTelecom.push({
        ...(existingPhoneEntry ?? { system: 'phone', use: 'mobile' }),
        system: 'phone',
        value: trimmedPhone,
      });
    }

    if (editingPatient?.id) {
      return {
        ...editingPatient,
        resourceType: 'Patient',
        id: editingPatient.id,
        name: [updatedName, ...remainingName],
        gender,
        birthDate,
        ...(updatedTelecom.length > 0 ? { telecom: updatedTelecom } : { telecom: [] }),
      };
    }

    return {
      resourceType: 'Patient',
      name: [updatedName],
      gender,
      birthDate,
      ...(updatedTelecom.length > 0 ? { telecom: updatedTelecom } : {}),
    };
  }

  // Submit create (`POST`) or update (`PUT`) to FHIR server or local demo store
  async function handleSavePatient(event: Event) {
    event.preventDefault();
    statusMessage = '';
    errorMessage = '';

    if (!validateForm()) return;

    saving = true;
    const payload = buildPatientPayload();

    try {
      if (useDemoMode) {
        const editingId = editingPatient?.id;
        if (editingId) {
          demoStore = demoStore.map((item) =>
            item.id === editingId ? { ...payload, id: editingId } : item
          );
          saveDemoStore(demoStore);
          statusMessage = `Updated demo patient "${formatFirstLast(payload)}" (ID: ${editingId}).`;
        } else {
          const maxNumericId = demoStore.reduce((max, item) => {
            const parsed = Number.parseInt(item.id ?? '', 10);
            return Number.isFinite(parsed) && parsed > max ? parsed : max;
          }, 100);
          const createdId = String(maxNumericId + 1);
          demoStore = [{ ...payload, id: createdId }, ...demoStore];
          saveDemoStore(demoStore);
          statusMessage = `Created demo patient "${formatFirstLast(payload)}" (ID: ${createdId}).`;
        }

        resetForm();
        loadPatients('reset');
        return;
      }

      if (editingPatient?.id) {
        const res = await axios.put<FhirPatient>(
          `${fhirBaseUrl}/Patient/${editingPatient.id}`,
          payload,
          { headers: { 'Content-Type': 'application/fhir+json' }, timeout: 12000 }
        );
        if (!res.data || res.status < 200 || res.status >= 300) {
          throw new Error(`Unexpected response status ${res.status}`);
        }
        statusMessage = `Updated patient "${formatFirstLast(payload)}" (ID: ${editingPatient.id}).`;
      } else {
        const res = await axios.post<FhirPatient>(
          `${fhirBaseUrl}/Patient`,
          payload,
          { headers: { 'Content-Type': 'application/fhir+json' }, timeout: 12000 }
        );
        if (!res.data || res.status < 200 || res.status >= 300) {
          throw new Error(`Unexpected response status ${res.status}`);
        }
        const createdId = res.data?.id ?? 'assigned by server';
        statusMessage = `Created patient "${formatFirstLast(payload)}" (ID: ${createdId}).`;
      }

      resetForm();
      await loadPatients('reset');
    } catch (err: unknown) {
      const actionLabel = editingPatient?.id ? 'Update failed' : 'Create failed';
      errorMessage = formatFhirError(err, actionLabel);
    } finally {
      saving = false;
    }
  }

  onMount(() => {
    loadPatients('reset');
  });
</script>

<svelte:window on:keydown={handleKeydown} />

<div class="min-h-screen bg-stone-50 text-stone-800">
  <main class="max-w-5xl mx-auto px-4 sm:px-6 py-8 space-y-6">
    <!-- App Header -->
    <header class="text-center space-y-1.5">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-orange-50 border border-orange-200 text-orange-700 text-xs font-semibold tracking-wide">
        <span class="h-1.5 w-1.5 rounded-full bg-orange-600"></span>
        <span>HL7 FHIR R4 • Svelte + TypeScript</span>
      </div>
      <h1 class="text-2xl sm:text-3xl font-bold tracking-tight text-stone-900">
        Patient Management App
      </h1>
      <p class="text-sm text-stone-500">
        Search, create, and update FHIR <code class="font-mono text-xs text-stone-700">Patient</code> resources
      </p>

      <div class="pt-2 flex flex-wrap items-center justify-center gap-2 text-xs">
        <button
          type="button"
          on:click={() => setDataMode(false)}
          class={`px-3 py-1 rounded-full font-medium border transition-colors cursor-pointer ${
            !useDemoMode
              ? 'bg-stone-900 text-white border-stone-900'
              : 'bg-white text-stone-600 border-stone-300 hover:bg-stone-100'
          }`}
        >
          Live FHIR Endpoint
        </button>
        <button
          type="button"
          on:click={() => setDataMode(true, false)}
          class={`px-3 py-1 rounded-full font-medium border transition-colors cursor-pointer ${
            useDemoMode
              ? 'bg-orange-600 text-white border-orange-600'
              : 'bg-white text-stone-600 border-stone-300 hover:bg-stone-100'
          }`}
        >
          Demo Mode (Seeded)
        </button>
        {#if useDemoMode}
          <button
            type="button"
            on:click={resetDemoRecords}
            class="px-2.5 py-1 rounded-full font-medium border border-stone-300 bg-white text-stone-700 hover:bg-stone-100 transition-colors cursor-pointer"
          >
            Reset Sample Data
          </button>
        {/if}
      </div>
    </header>

    {#if autoFallbackActive}
      <div class="p-3.5 rounded-xl bg-amber-50 border border-amber-200 text-amber-900 text-sm flex flex-wrap items-center justify-between gap-2">
        <span>
          Live FHIR server was slow or unreachable, so <strong>Demo Mode</strong> activated automatically with sample patients.
        </span>
        <button
          type="button"
          on:click={() => setDataMode(false)}
          class="text-xs font-semibold underline hover:text-amber-950 cursor-pointer"
        >
          Retry Live FHIR
        </button>
      </div>
    {/if}

    <!-- Create / Edit Patient Form -->
    <section
      bind:this={formSectionEl}
      class={`bg-white border border-stone-200 border-t-4 rounded-xl p-5 sm:p-6 shadow-sm transition-colors ${
        editingPatient ? 'border-t-amber-500' : 'border-t-orange-600'
      }`}
    >
      <div class="flex items-center justify-between mb-4">
        <div class="flex items-center gap-2.5">
          <h2 class="text-lg font-semibold text-stone-900">
            {editingPatient ? 'Edit Patient' : 'Create New Patient'}
          </h2>
          {#if editingPatient}
            <span class="px-2 py-0.5 text-xs font-mono font-medium rounded-md bg-amber-50 text-amber-800 border border-amber-200">
              ID: {editingPatient.id}
            </span>
          {/if}
        </div>
        {#if editingPatient}
          <button
            type="button"
            on:click={resetForm}
            class="text-xs font-medium px-2.5 py-1 rounded-md text-stone-600 hover:text-stone-900 hover:bg-stone-100 transition-colors cursor-pointer"
          >
            Cancel Edit (Esc)
          </button>
        {/if}
      </div>

      <form on:submit={handleSavePatient} novalidate class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div>
          <label for="givenName" class="block text-sm font-medium text-stone-700 mb-1">
            First Name <span class="text-orange-600">*</span>
          </label>
          <input
            id="givenName"
            type="text"
            bind:value={givenName}
            placeholder="e.g., Jordan"
            class="w-full rounded-lg border border-stone-300 px-3 py-2 text-sm text-stone-900 placeholder:text-stone-400 focus:outline-none focus:border-orange-500 focus:ring-2 focus:ring-orange-500/20"
          />
          {#if formErrors.givenName}
            <p class="text-xs text-red-600 mt-1">{formErrors.givenName}</p>
          {/if}
        </div>

        <div>
          <label for="familyName" class="block text-sm font-medium text-stone-700 mb-1">
            Last Name <span class="text-orange-600">*</span>
          </label>
          <input
            id="familyName"
            type="text"
            bind:value={familyName}
            placeholder="e.g., Alvarez"
            class="w-full rounded-lg border border-stone-300 px-3 py-2 text-sm text-stone-900 placeholder:text-stone-400 focus:outline-none focus:border-orange-500 focus:ring-2 focus:ring-orange-500/20"
          />
          {#if formErrors.familyName}
            <p class="text-xs text-red-600 mt-1">{formErrors.familyName}</p>
          {/if}
        </div>

        <div>
          <label for="gender" class="block text-sm font-medium text-stone-700 mb-1">
            Gender <span class="text-orange-600">*</span>
          </label>
          <select
            id="gender"
            bind:value={gender}
            class="w-full rounded-lg border border-stone-300 px-3 py-2 text-sm text-stone-900 bg-white focus:outline-none focus:border-orange-500 focus:ring-2 focus:ring-orange-500/20"
          >
            <option value="">Select gender...</option>
            <option value="female">Female</option>
            <option value="male">Male</option>
            <option value="other">Other</option>
            <option value="unknown">Unknown</option>
          </select>
          {#if formErrors.gender}
            <p class="text-xs text-red-600 mt-1">{formErrors.gender}</p>
          {/if}
        </div>

        <div>
          <label for="birthDate" class="block text-sm font-medium text-stone-700 mb-1">
            Date of Birth <span class="text-orange-600">*</span>
          </label>
          <input
            id="birthDate"
            type="date"
            max={getLocalTodayIso()}
            bind:value={birthDate}
            class="w-full rounded-lg border border-stone-300 px-3 py-2 text-sm text-stone-900 focus:outline-none focus:border-orange-500 focus:ring-2 focus:ring-orange-500/20"
          />
          {#if formErrors.birthDate}
            <p class="text-xs text-red-600 mt-1">{formErrors.birthDate}</p>
          {/if}
        </div>

        <div class="md:col-span-2">
          <label for="phone" class="block text-sm font-medium text-stone-700 mb-1">
            Phone Number
            {#if editingPatient && !hadPhoneOnLoad}
              <span class="text-xs font-normal text-stone-500">(Optional for existing record)</span>
            {:else}
              <span class="text-orange-600">*</span>
            {/if}
          </label>
          <input
            id="phone"
            type="tel"
            bind:value={phone}
            placeholder="e.g., +1-555-0192"
            class="w-full rounded-lg border border-stone-300 px-3 py-2 text-sm text-stone-900 placeholder:text-stone-400 focus:outline-none focus:border-orange-500 focus:ring-2 focus:ring-orange-500/20"
          />
          {#if formErrors.phone}
            <p class="text-xs text-red-600 mt-1">{formErrors.phone}</p>
          {/if}
        </div>

        <div class="md:col-span-2 flex items-center gap-3 pt-1">
          <button
            type="submit"
            disabled={saving}
            class="px-4 py-2 text-sm font-medium rounded-lg bg-orange-600 text-white hover:bg-orange-700 active:bg-orange-800 disabled:opacity-50 shadow-xs transition-colors cursor-pointer"
          >
            {saving
              ? 'Saving...'
              : editingPatient
                ? 'Update Patient'
                : 'Create Patient'}
          </button>
        </div>
      </form>
    </section>

    <!-- Search, Sort, Page Size & Pagination Controls -->
    <section class="bg-white border border-stone-200 rounded-xl p-4 sm:p-5 shadow-sm space-y-3.5">
      <form on:submit={handleSearchSubmit} class="flex flex-wrap items-end gap-3">
        <div class="flex-1 min-w-45">
          <label for="searchName" class="block text-xs font-medium text-stone-600 mb-1">
            Search by Name
          </label>
          <input
            id="searchName"
            type="text"
            bind:value={searchName}
            placeholder="First or last name..."
            class="w-full rounded-lg border border-stone-300 px-3 py-1.5 text-sm text-stone-900 placeholder:text-stone-400 focus:outline-none focus:border-orange-500 focus:ring-2 focus:ring-orange-500/20"
          />
        </div>

        <div class="flex-1 min-w-45">
          <label for="searchPhone" class="block text-xs font-medium text-stone-600 mb-1">
            Search by Phone Number
          </label>
          <input
            id="searchPhone"
            type="text"
            bind:value={searchPhone}
            placeholder="Phone number..."
            class="w-full rounded-lg border border-stone-300 px-3 py-1.5 text-sm text-stone-900 placeholder:text-stone-400 focus:outline-none focus:border-orange-500 focus:ring-2 focus:ring-orange-500/20"
          />
        </div>

        <button
          type="submit"
          class="px-4 py-1.5 text-sm font-medium rounded-lg bg-orange-600 text-white hover:bg-orange-700 active:bg-orange-800 transition-colors cursor-pointer"
        >
          Search
        </button>

        <button
          type="button"
          on:click={clearSearch}
          class="px-3.5 py-1.5 text-sm font-medium rounded-lg border border-stone-300 bg-white text-stone-700 hover:bg-stone-50 transition-colors cursor-pointer"
        >
          Clear
        </button>
      </form>

      {#if hasActiveSearch}
        <div class="flex items-center justify-between text-xs text-orange-800 bg-orange-50 border border-orange-200 rounded-lg px-3 py-1.5">
          <div>
            Active filter:
            {#if activeSearchName}
              <span class="font-mono font-semibold">name="{activeSearchName}"</span>
            {/if}
            {#if activeSearchName && activeSearchPhone}
              <span>&</span>
            {/if}
            {#if activeSearchPhone}
              <span class="font-mono font-semibold">telecom="{activeSearchPhone}"</span>
            {/if}
          </div>
          <button
            type="button"
            on:click={clearSearch}
            class="underline font-medium hover:text-orange-950 cursor-pointer"
          >
            Reset
          </button>
        </div>
      {/if}

      <div class="flex flex-wrap items-center justify-between gap-3 pt-3 border-t border-stone-100">
        <div class="flex flex-wrap items-center gap-3">
          <div>
            <label for="sortBy" class="text-xs font-medium text-stone-600 mr-1.5">
              Sort By (<code class="font-mono text-stone-700">_sort</code>):
            </label>
            <select
              id="sortBy"
              bind:value={sortBy}
              on:change={handleSortOrSizeChange}
              class="rounded-lg border border-stone-300 px-2.5 py-1 text-sm text-stone-800 bg-white focus:outline-none focus:border-orange-500 focus:ring-2 focus:ring-orange-500/20"
            >
              <option value="family,given">Name (A–Z ↑)</option>
              <option value="-family,-given">Name (Z–A ↓)</option>
              <option value="birthdate">Birth Date (Oldest First ↑)</option>
              <option value="-birthdate">Birth Date (Newest First ↓)</option>
              <option value="-_lastUpdated">Recently Updated</option>
            </select>
          </div>

          <div>
            <label for="pageSize" class="text-xs font-medium text-stone-600 mr-1.5">
              FHIR <code class="font-mono text-stone-700">_count</code>:
            </label>
            <select
              id="pageSize"
              bind:value={pageSize}
              on:change={handleSortOrSizeChange}
              class="rounded-lg border border-stone-300 px-2.5 py-1 text-sm text-stone-800 bg-white focus:outline-none focus:border-orange-500 focus:ring-2 focus:ring-orange-500/20"
            >
              <option value={15}>15</option>
              <option value={25}>25</option>
              <option value={50}>50</option>
            </select>
          </div>
        </div>

        <div class="flex items-center gap-2">
          <span class="text-xs font-medium text-stone-500 mr-1">Page {pageNumber}</span>
          <button
            type="button"
            on:click={() => loadPatients('prev')}
            disabled={loading || !prevUrl}
            class="px-3 py-1.5 text-sm font-medium rounded-lg border border-stone-300 bg-white text-stone-700 hover:bg-stone-50 disabled:opacity-40 transition-colors cursor-pointer"
          >
            Previous
          </button>
          <button
            type="button"
            on:click={() => loadPatients('next')}
            disabled={loading || !nextUrl}
            class="px-3 py-1.5 text-sm font-medium rounded-lg bg-stone-800 text-white hover:bg-stone-700 disabled:opacity-40 transition-colors cursor-pointer"
          >
            Next
          </button>
        </div>
      </div>
    </section>

    <!-- Status & Error Feedback Banners -->
    {#if statusMessage}
      <div class="p-3.5 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm">
        {statusMessage}
      </div>
    {/if}

    {#if errorMessage}
      <div class="p-3.5 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm">
        {errorMessage}
      </div>
    {/if}

    <!-- Patient Listing Table -->
    {#if loading}
      <div class="bg-white border border-stone-200 rounded-xl p-10 text-center text-sm text-stone-500 shadow-sm">
        Loading patients from FHIR server...
      </div>
    {:else if patients.length === 0}
      <div class="bg-white border border-stone-200 rounded-xl p-10 text-center text-sm text-stone-500 shadow-sm">
        No matching patients found.
      </div>
    {:else}
      <div class="space-y-2.5">
        <div class="flex items-center justify-between text-xs text-stone-500 px-1">
          <span>
            Showing <strong class="font-semibold text-stone-700">{patients.length}</strong> patient{patients.length === 1 ? '' : 's'}
          </span>
          <span
            class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-white text-stone-600 border border-stone-200 font-mono shadow-2xs"
          >
            <span>_sort=</span>
            <span class="font-semibold text-orange-700">{sortBy}</span>
          </span>
        </div>

        <div class="overflow-x-auto border border-stone-200 rounded-xl shadow-sm bg-white">
          <table class="min-w-full divide-y divide-stone-200 text-left text-sm">
            <thead class="bg-stone-100/80 text-stone-700 text-xs uppercase tracking-wider font-semibold">
              <tr>
                <th class="px-4 py-3">Patient ID</th>
                <th class="px-4 py-3">
                  <button
                    type="button"
                    on:click={toggleNameSort}
                    class="inline-flex items-center gap-1.5 hover:text-stone-950 transition-colors cursor-pointer"
                    title="Click to toggle Name sort order"
                  >
                    <span>First & Last Name</span>
                    <span
                      aria-hidden="true"
                      class={sortBy === 'family,given' || sortBy === '-family,-given'
                        ? 'text-orange-600 font-bold'
                        : 'text-stone-400'}
                    >
                      {getNameSortArrow()}
                    </span>
                  </button>
                </th>
                <th class="px-4 py-3">Gender</th>
                <th class="px-4 py-3">
                  <button
                    type="button"
                    on:click={toggleBirthDateSort}
                    class="inline-flex items-center gap-1.5 hover:text-stone-950 transition-colors cursor-pointer"
                    title="Click to toggle Date of Birth sort order"
                  >
                    <span>Date of Birth</span>
                    <span
                      aria-hidden="true"
                      class={sortBy === 'birthdate' || sortBy === '-birthdate'
                        ? 'text-orange-600 font-bold'
                        : 'text-stone-400'}
                    >
                      {getBirthDateSortArrow()}
                    </span>
                  </button>
                </th>
                <th class="px-4 py-3">Phone</th>
                <th class="px-4 py-3 text-right">Actions</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-stone-200">
              {#each patients as patient (patient.id)}
                <tr
                  class={editingPatient?.id && editingPatient.id === patient.id
                    ? 'bg-amber-50/80'
                    : 'hover:bg-orange-50/40 transition-colors'}
                >
                  <td
                    title={patient.id ?? ''}
                    class="px-4 py-3 font-mono text-xs text-stone-500 max-w-36 truncate"
                  >
                    {patient.id ?? '—'}
                  </td>
                  <td class="px-4 py-3 font-medium text-stone-900">{formatFirstLast(patient)}</td>
                  <td class="px-4 py-3">
                    {#if patient.gender}
                      <span class="inline-block px-2 py-0.5 text-xs font-medium capitalize rounded-md bg-stone-100 text-stone-700 border border-stone-200/80">
                        {patient.gender}
                      </span>
                    {:else}
                      <span class="text-stone-400">—</span>
                    {/if}
                  </td>
                  <td class="px-4 py-3 text-stone-600 tabular-nums">{patient.birthDate ?? '—'}</td>
                  <td class="px-4 py-3 text-stone-600">{extractPhone(patient) || '—'}</td>
                  <td class="px-4 py-3 text-right">
                    <button
                      type="button"
                      on:click={() => startEdit(patient)}
                      class="px-3 py-1 text-xs font-medium rounded-md border border-stone-300 bg-white text-stone-700 hover:border-orange-300 hover:bg-orange-50 hover:text-orange-700 transition-colors cursor-pointer"
                    >
                      Edit
                    </button>
                  </td>
                </tr>
              {/each}
            </tbody>
          </table>
        </div>
      </div>
    {/if}
  </main>
</div>