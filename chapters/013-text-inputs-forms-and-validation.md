# Chapter 013: Text Inputs, Forms, and Validation

## Goals

Build a controlled form, select useful keyboard options, validate values with clear messages, handle submission, and keep the form usable while the keyboard is open.

## 1. A text field is a component, not a browser input

React Native's `TextInput` accepts text from the platform keyboard. For predictable UI, connect `value` and `onChangeText` to state.

```tsx
const [email, setEmail] = useState('');

<TextInput
  value={email}
  onChangeText={setEmail}
  placeholder="you@example.com"
  keyboardType="email-address"
  autoCapitalize="none"
  autoCorrect={false}
/>
```

The keyboard settings are hints. They make entry easier but do not validate or guarantee what the user enters.

## 2. Choose options for the expected value

Useful `TextInput` options include:

- `keyboardType`: request a keyboard layout such as email, numeric, or phone.
- `autoCapitalize`: control automatic capitalization when appropriate.
- `autoCorrect`: enable or disable text correction.
- `secureTextEntry`: obscure a password field.
- `returnKeyType`: give the keyboard's return key a useful label.
- `onSubmitEditing`: respond when the user submits from the keyboard.
- `multiline`: accept longer text.

Check the current component documentation and platform behavior for details. Keep labels visible or accessible; a placeholder disappears as soon as the user types and should not be the only label.

## 3. Keep related fields together

For a small form, an object state can hold related values:

```tsx
type SignInValues = { email: string; password: string };

const [values, setValues] = useState<SignInValues>({ email: '', password: '' });

function updateEmail(email: string) {
  setValues(previous => ({ ...previous, email }));
}
```

The spread preserves the other field. Do not mutate `values.email` directly.

## 4. Validate and explain errors

Validation should help users correct an input. Start with simple, understandable rules. Avoid pretending a small regular expression can verify that an email address truly exists; only a server can confirm account ownership.

```tsx
function validateEmail(value: string) {
  const trimmed = value.trim();
  if (!trimmed) return 'Enter your email address.';
  if (!trimmed.includes('@')) return 'Enter an email address with @.';
  return '';
}
```

This example checks only a basic format. Production rules should match the application's needs and server behavior. Validate on the server too; client-side checks can be bypassed.

Show the message near the field and associate it with the field where your accessibility setup supports it:

```tsx
<TextInput
  value={email}
  onChangeText={setEmail}
  accessibilityLabel="Email address"
  accessibilityHint={emailError || 'Enter the email used for your account'}
/>
{emailError ? <Text accessibilityRole="alert">{emailError}</Text> : null}
```

The exact accessibility APIs vary by platform and version. Test with screen readers; do not assume a visible error is automatically announced.

## 5. Submit a form

A good submission flow prevents empty input, gives feedback, and handles failure. Keep the validation rule close to the submission behavior so the form cannot submit invalid data by a different path.

```tsx
function EmailForm() {
  const [email, setEmail] = useState('');
  const [error, setError] = useState('');
  const [message, setMessage] = useState('');

  async function handleSubmit() {
    const validationMessage = validateEmail(email);
    setError(validationMessage);
    setMessage('');
    if (validationMessage) return;

    try {
      await saveEmail(email.trim());
      setMessage('Email saved.');
    } catch {
      setMessage('Could not save your email. Try again.');
    }
  }

  return (
    <View>
      <Text>Email address</Text>
      <TextInput
        value={email}
        onChangeText={value => { setEmail(value); setError(''); }}
        keyboardType="email-address"
        autoCapitalize="none"
        autoCorrect={false}
      />
      {error ? <Text>{error}</Text> : null}
      <Pressable onPress={handleSubmit} accessibilityRole="button">
        <Text>Save email</Text>
      </Pressable>
      {message ? <Text>{message}</Text> : null}
    </View>
  );
}
```

For a network-backed form, add an `isSubmitting` state, disable repeated submissions, and show a loading state. Keep the text field's value after failure so the user does not need to type again.

## 6. Keyboard and focus behavior

Forms should remain usable when the keyboard appears. On a screen with several fields, ensure the focused field and submit action remain reachable. `ScrollView`, platform keyboard handling, and navigation configuration may be needed. Keyboard behavior can differ between Android and iOS, so test both.

Set a logical sequence: email, password, submit. Use a helpful return key type, and when appropriate, move focus to the next field on submission. Avoid automatically dismissing the keyboard when the user may still need it.

## 7. Passwords and sensitive values

Use `secureTextEntry` for password entry. Do not log passwords or store them in plain text. Authentication tokens and secrets need secure handling; a normal preference store is not necessarily a secure credential store. See the security chapter before implementing real authentication.

## 8. Common form mistakes

- Updating a different state variable than the one supplied as `value`.
- Using only a placeholder instead of a persistent label.
- Assuming keyboard type ensures valid input.
- Showing no error message after a rejected submission.
- Clearing the user's input when a request fails.
- Disabling a button visually but leaving its handler active.
- Testing only with the keyboard closed.

## Exercises

1. What two props make a `TextInput` controlled?
2. Does `keyboardType="numeric"` guarantee that a value contains only digits?
3. Give one reason a placeholder should not be the only field label.
4. Where should important input validation also happen when data is submitted to a server?
5. What feedback should a form show when the network request fails?

### Exercise answers

1. `value` and `onChangeText`.
2. No. It only requests a keyboard layout. Input still needs validation.
3. The placeholder disappears after typing, and its meaning may not be announced clearly by assistive technology.
4. On the server, because client-side checks can be bypassed.
5. A clear error and a way to retry, while preserving the user's input where possible.

## Challenge: contact request form

Build a form with a name, email, and message. Require a non-empty name and message, perform a basic email check, show field-level errors, and display a success or failure message after submission. Do not clear the fields after failure.

### Challenge answer

```tsx
type ContactValues = { name: string; email: string; message: string };

const [values, setValues] = useState<ContactValues>({ name: '', email: '', message: '' });
const [errors, setErrors] = useState<Partial<ContactValues>>({});
const [notice, setNotice] = useState('');

function validate(values: ContactValues) {
  const next: Partial<ContactValues> = {};
  if (!values.name.trim()) next.name = 'Enter your name.';
  if (!values.email.trim() || !values.email.includes('@')) next.email = 'Enter a valid email address.';
  if (!values.message.trim()) next.message = 'Write a message.';
  return next;
}

async function submit() {
  const nextErrors = validate(values);
  setErrors(nextErrors);
  setNotice('');
  if (Object.keys(nextErrors).length > 0) return;

  try {
    await sendContactRequest(values);
    setNotice('Your message was sent.');
  } catch {
    setNotice('Could not send your message. Check your connection and try again.');
  }
}
```

Render one labeled `TextInput` per value, show each corresponding `errors.name`, `errors.email`, or `errors.message`, and connect each field with an immutable update such as `setValues(previous => ({ ...previous, name }))`. The basic email check is only illustrative; the server must validate the request too.

## Key takeaway

Controlled fields make form state explicit. Keyboard options improve entry but are not validation. Give fields clear labels, explain errors, preserve user input on failure, and test with the keyboard open on each target platform.

## References

- [React Native: TextInput](https://reactnative.dev/docs/textinput)
- [React: Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
- [React Native: Keyboard](https://reactnative.dev/docs/keyboard)
