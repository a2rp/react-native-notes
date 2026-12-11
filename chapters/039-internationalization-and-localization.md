# Chapter 039: Internationalization and Localization

## Goals

By the end of this chapter, you will be able to:

- Explain internationalization (i18n) and localization (l10n).
- Keep user-facing text in translation resources.
- Format dates and numbers using a locale-aware API.
- Plan for text expansion, right-to-left layouts, and per-app languages.
- Test localization as a real product feature.

## 1. Internationalization versus localization

**Internationalization** means designing the app so it can support different languages and regions without rewriting its structure. **Localization** means adapting the app for a particular language or region: translated text, number formats, units, dates, currency, and sometimes images or cultural conventions.

Do not assume that one language maps to one country. Spanish is used in many regions with different conventions; English also has regional spelling and formatting differences. A locale such as `en-GB` or `en-US` carries more information than simply `en`.

## 2. Keep translations out of screen components

Use stable keys rather than repeating English text throughout the app:

```ts
export const messages = {
  en: {
    welcome: 'Welcome, %{name}!',
    save: 'Save',
    cancel: 'Cancel',
  },
  hi: {
    welcome: 'स्वागत है, %{name}!',
    save: 'सहेजें',
    cancel: 'रद्द करें',
  },
} as const;
```

This example shows the idea of interpolation. In a real app, a localization library such as `i18n-js`, `i18next`, `react-intl`, or another maintained tool can manage lookup, interpolation, fallback, and plurals. Expo's localization guide uses `expo-localization` and an i18n library.

Install Expo's locale API with:

```bash
npx expo install expo-localization
```

The system locale can be read with `getLocales()`:

```ts
import { getLocales } from 'expo-localization';

const deviceLocale = getLocales()[0]?.languageTag ?? 'en-US';
console.log(deviceLocale); // e.g. "en-US" or "hi-IN"
```

Prefer the full `languageTag` where regional formatting matters. Locale preferences may change through device settings, so do not assume the value never changes during the app's lifetime. See [Expo Localization](https://docs.expo.dev/versions/latest/sdk/localization/) and the [Expo localization guide](https://docs.expo.dev/guides/localization/).

## 3. Add a language fallback

The app should behave sensibly if a translation is missing. Choose a fallback language and make missing keys visible during development. Do not silently render an empty string.

An i18n library usually provides fallback configuration. A small manual example can help explain it:

```ts
type Language = 'en' | 'hi';
type TranslationKey = 'save' | 'profile';

const translations: Record<Language, Partial<Record<TranslationKey, string>>> = {
  en: { save: 'Save', profile: 'Profile' },
  hi: { save: 'सहेजें' },
};

function getMessage(language: Language, key: TranslationKey) {
  return translations[language][key] ?? translations.en[key] ?? key;
}
```

For a real app, typed translation keys and a library are safer than growing a custom lookup function. Have translators work with context: a short note explaining whether “Open” means open a file, open a door, or a store's opening status can prevent awkward translations.

## 4. Format numbers, dates, and currency

Use locale-aware formatting instead of hard-coding separators and symbols:

```ts
const amount = 123456.78;
const locale = 'de-DE';

const numberText = new Intl.NumberFormat(locale).format(amount);
const currencyText = new Intl.NumberFormat(locale, {
  style: 'currency',
  currency: 'EUR',
}).format(amount);

const dateText = new Intl.DateTimeFormat(locale, {
  dateStyle: 'medium',
}).format(new Date('2026-03-08T12:00:00Z'));

console.log(numberText);   // e.g. "123.456,78"
console.log(currencyText); // e.g. "123.456,78 €"
console.log(dateText);     // locale-dependent order and wording
```

Exact punctuation and spacing are locale-dependent. Never build currency text by concatenating a symbol and a number. The same amount may use different grouping, decimal, and currency placement rules.

Also consider time zones, calendars, 12/24-hour preference, measurement units, and plural categories. For example, “1 item” and “2 items” cannot be handled correctly by simply appending an `s` in every language.

## 5. Use plural-aware messages

Plural rules vary by language. English commonly uses a singular form for one and a plural form for other counts; some languages have several categories. Use a library that supports ICU-style plural messages or `Intl.PluralRules` rather than hard-coding English grammar.

Conceptual ICU-style example:

```text
{count, plural,
  one {# item is selected}
  other {# items are selected}
}
```

The localization library selects the right category and inserts the count. Keep the whole sentence in the translation resource so translators can reorder it naturally.

## 6. Design for longer and shorter text

Translated text may be much longer or shorter than the source. Avoid fixed-width buttons that fit only English labels. Allow text to wrap, use flexible layout, and test the largest supported accessibility font size. Do not truncate essential warnings or consent text without a way to read the full content.

Avoid composing a sentence from fragments such as `"Hello " + name + "!"`. Some languages use a different word order or punctuation. Use interpolation in a full translatable sentence.

## 7. Right-to-left (RTL) support

Languages such as Arabic and Hebrew use right-to-left writing. RTL support affects layout, navigation direction, icons, alignment, and mixed-direction text. React Native's `I18nManager` provides RTL information and layout behavior; the Expo Localization config plugin can declare RTL support.

For an Expo app, configuration can include:

```json
{
  "expo": {
    "plugins": [
      [
        "expo-localization",
        {
          "supportsRTL": true,
          "supportedLocales": ["en", "ar", "hi"]
        }
      ]
    ]
  }
}
```

Configuration changes that affect native projects may require a new native build. Check the current Expo guide and test the real app after rebuilding. Prefer logical layout intent such as start/end alignment where supported instead of assuming left always means start. Some icons, such as a play triangle or a physical back arrow, may need direction-aware handling; other icons, such as a clock, should not be mirrored.

`I18nManager.forceRTL()` is useful for development testing, but it persists and takes effect on a later app start. Do not use it as a production language switch. See [React Native I18nManager](https://reactnative.dev/docs/i18nmanager).

## 8. App language preferences

Modern Android and iOS versions can allow users to select a language for an individual app in system settings. Declare supported locales as required by the platform and read the active locale. If you also offer an in-app language selector, make its behavior clear and make sure it does not conflict with the system preference.

When changing language while the app is open, update the translation provider so screens rerender. If native strings such as permission prompts are localized through the app configuration, rebuild the native binary to include those resources.

## 9. Localization testing

Test more than “does the translation appear?” Check:

- Every string has a translation or intentional fallback.
- Text fits on small screens and at large font sizes.
- Numbers, dates, and currency use the expected locale conventions.
- RTL navigation, text alignment, and icons make sense.
- Screen readers pronounce the translated labels correctly.
- Permission prompts and store metadata use the intended languages.
- Pseudolocalized or unusually long strings expose layout assumptions early.

Use real translators for user-facing copy. Machine translation may help draft, but it should be reviewed by someone fluent in the language and context.

## Exercises

1. What is the difference between internationalization and localization?
2. Why should a full sentence be translated instead of concatenating translated fragments?
3. Why should currency use `Intl.NumberFormat` rather than symbol concatenation?
4. What is one visual detail to verify in RTL mode besides text alignment?

### Exercise answers

1. Internationalization prepares the app to support different locales; localization adapts it to a particular language or region.
2. Word order and grammar can change between languages, so translators need to control the complete sentence.
3. Currency symbols, decimal separators, grouping, and symbol placement vary by locale.
4. Check navigation direction, directional icons, mixed-direction text, and touch/layout behavior.

## Challenge: localize an expense summary

Create an expense summary that supports English and Hindi, formats an amount as Indian rupees, shows a localized date, and displays the right “expense/expenses” message.

### Challenge answer: suggested plan

1. Keep all full sentence messages and interpolation keys in translation resources for `en` and `hi`.
2. Detect the active language through the system locale or an explicit user preference, and define a fallback.
3. Format the amount with `Intl.NumberFormat(locale, { style: 'currency', currency: 'INR' })`.
4. Format the date with `Intl.DateTimeFormat(locale, { dateStyle: 'medium' })` and decide which time zone the product requires.
5. Use a plural-aware message API; do not assume adding `s` works in Hindi.
6. Test long translated text, small screens, large accessibility text, and a missing-key fallback.
7. If adding RTL support later, test an RTL locale on Android and iOS rather than assuming layouts will automatically be correct.

## Key takeaways

- Separate translatable messages from screen code and provide a clear fallback.
- Use full locale identifiers when formatting regional content.
- Format numbers, dates, and currency with locale-aware APIs.
- Use plural-aware translation tools and avoid sentence fragments.
- Plan for text expansion, RTL layouts, and system app-language settings.
- Test localization on actual screen sizes and with accessibility features.

## References

- [Expo Localization API](https://docs.expo.dev/versions/latest/sdk/localization/)
- [Expo localization guide](https://docs.expo.dev/guides/localization/)
- [React Native I18nManager](https://reactnative.dev/docs/i18nmanager)
- [React Native Flexbox layout direction](https://reactnative.dev/docs/flexbox)
- [MDN: Intl.NumberFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat)
