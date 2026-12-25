# The Ultimate App for Sleeping

Need to get up at 7:00 AM? If you usually take 15 minutes to fall asleep, the calculator suggests 9:45 PM for six cycles or 11:15 PM for five.

## Try it

- **Wake Up At** works backward from your alarm to suggest bedtimes.
- **Sleep Now** starts with the current time and suggests when to set your alarm.

You can switch between English and Spanish and change the time you usually take to fall asleep.

## The calculation

Each suggestion uses three to six cycles of 90 minutes each. For example, five cycles take 7 hours and 30 minutes. Add 15 minutes to fall asleep and you get 7 hours and 45 minutes in bed.

Real sleep cycles vary. These times are estimates for planning your evening. The app doesn’t measure your sleep.

## Development

The app uses React, TypeScript, Vite, Tailwind CSS and Motion. From the repository root, use [Bun](https://bun.sh/) with the checked-in lockfile:

```sh
bun install --frozen-lockfile
bun run dev
```

Open the local URL printed by Vite. Run `bun run build` to check TypeScript and bundle the app.

The [time calculations](src/utils/sleepLogic.ts) are separate from the [React controls](src/components/CalculatorCard.tsx). The [English and Spanish copy](src/i18n/translations.ts) lives in one file.

## License

[MIT](LICENSE)
