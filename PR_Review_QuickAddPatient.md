# PR Review — QuickAddPatient.tsx

Changes requested.

---

First thing — this won't compile. There's a syntax error on the router.push line:

```tsx
router.push`/patients/${data.id}`)
```

needs to be:

```tsx
router.push(`/patients/${data.id}`)
```

Bigger concern: why is SSN on a quick-add form? We're sending it as raw JSON in the request body with no masking, no encryption, nothing. If this ever gets logged or intercepted, that's a HIPAA nightmare. I'd pull it off this form entirely and handle it in a separate, secured flow. Same goes for insurance ID to a lesser degree. If there's a business reason it has to live here, let's talk about it — but it can't ship like this.

The fetch call is missing `Content-Type: application/json` in the headers. Without it the server probably won't parse the body, so you'll get silent failures where the patient record is either empty or never created. Also, we never check `res.ok` — if the API returns a 400 or 500, we just barrel through to `onSuccess` and redirect like everything's fine.

Here's roughly what the submit handler should look like:

```tsx
const res = await fetch('/api/patients', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(formData),
})

if (!res.ok) {
  const errorData = await res.json().catch(() => ({}))
  throw new Error(errorData.message || `Request failed (${res.status})`)
}

const data = await res.json()
onSuccess(data)
router.push(`/patients/${data.id}`)
```

And wrap the whole thing in try/catch/finally — right now if `onSuccess` or `router.push` throws, `setLoading(false)` never gets called and the button is stuck on "Adding..." permanently.

The `useEffect` that calculates age from DOB is risky. It calls `setFormData` inside itself, which creates a new object, which could retrigger the effect. But honestly the deeper issue is: why are we storing age in form state at all? Age is just a function of DOB and today's date. Compute it when you need it, don't persist it. Delete the effect, delete `calculateAge` from the component, let the server derive it.

Validation needs work. We're only checking if four fields are truthy — no email format check, no guard against future DOB dates, no whitespace trimming on names. And the user just gets "Please fill all required fields" with no indication of which field is the problem. Inline errors per field would be a big improvement here.

The file is `.tsx` but there's zero TypeScript in it. `formData` is `{}`, props are untyped, event handlers are `any`. For a patient data form I think we need proper interfaces — it's the kind of place where a typo in a field name causes a bug that's really hard to catch otherwise.

```tsx
interface PatientFormData {
  firstName?: string
  lastName?: string
  dob?: string
  email?: string
  phone?: string
  ssn?: string
  insuranceId?: string
}

interface QuickAddPatientProps {
  onSuccess: (data: { id: string }) => void
}
```

On the accessibility side — the labels aren't wired to the inputs (missing `htmlFor`/`id` pairs), so screen readers can't associate them. The error div needs `role="alert"` to be announced. And using red text as the only error indicator doesn't work for colorblind users.

```tsx
<label htmlFor="firstName">First Name *</label>
<input id="firstName" name="firstName" required aria-required="true" onChange={handleChange} />
```

```tsx
{error && <div role="alert">{error}</div>}
```

Phone field should be `type="tel"` for mobile keyboards.

A couple smaller things: no CSRF token on the request, `err.message` gets rendered directly into the DOM which is an XSS risk if the API ever echoes back user input in error messages, and there's no request cancellation if the component unmounts mid-flight.

For testing — I'd focus on three things: the validation logic (each field missing individually, bad email formats, future DOB), the submit flow (mock fetch, verify it's called correctly, verify error handling on non-200 responses), and at least one `jest-axe` pass on the rendered form.

```tsx
test('shows error when required fields are empty', () => {
  render(<QuickAddPatient onSuccess={jest.fn()} />)
  fireEvent.click(screen.getByText('Add Patient'))
  expect(screen.getByRole('alert')).toBeInTheDocument()
})

test('calls API with correct headers on valid submission', async () => {
  global.fetch = jest.fn().mockResolvedValue({
    ok: true,
    json: () => Promise.resolve({ id: '123' }),
  })

  render(<QuickAddPatient onSuccess={jest.fn()} />)

  fireEvent.change(screen.getByLabelText('First Name *'), {
    target: { value: 'Jane', name: 'firstName' },
  })

  fireEvent.click(screen.getByText('Add Patient'))

  await waitFor(() => {
    expect(fetch).toHaveBeenCalledWith('/api/patients', expect.objectContaining({
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
    }))
  })
})
```

Let me know when you've got a revision up — the main things blocking merge are the syntax error, the SSN situation, the missing content-type header, and the lack of response status checking. Everything else can be follow-up work if needed.
