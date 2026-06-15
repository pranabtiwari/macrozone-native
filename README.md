# MacroZone

A mobile app for tracking meals and monitoring daily macronutrient intake built with React Native and Expo.

## Features

- Add meals with calorie and macro information
- Track daily totals for calories, protein, carbs, and fat
- View all meals or recent meals on the home screen
- Share and copy meal data
- Haptic feedback for interactions
- Daily reminder notifications (iOS)
- Data persistence with AsyncStorage
- Tab-based navigation with a modern UI

## Tech Stack

- [React Native](https://reactnative.dev/) with [Expo](https://expo.dev/) (SDK 55)
- [Expo Router](https://docs.expo.dev/router/introduction/) (file-based routing)
- [AsyncStorage](https://react-native-async-storage.github.io/async-storage/) for local data persistence
- [Expo Notifications](https://docs.expo.dev/versions/latest/sdk/notifications/) for reminders
- [Expo Haptics](https://docs.expo.dev/versions/latest/sdk/haptics/) for tactile feedback
- TypeScript

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm or yarn
- Expo CLI installed globally (`npm install -g expo-cli`)
- iOS Simulator (for Mac) or Android Emulator, or a physical device

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd macrozone-master
```

2. Install dependencies:
```bash
npm install
# or
yarn install
```

3. Start the Expo development server:
```bash
npm run start
# or
yarn start
```

4. Follow the prompts to run on:
   - iOS Simulator: Press `i`
   - Android Emulator: Press `a`
   - Physical device: Scan the QR code with Expo Go app

## Project Structure

```
src/
├── app/                    # App routing and layouts
│   ├── _layout.tsx        # Root layout
│   └── (tabs)/            # Tab-based navigation
│       ├── _layout.tsx    # Tab layout
│       ├── index.tsx      # Home screen
│       ├── add-meal.tsx   # Add meal form
│       └── meals.tsx      # All meals view
├── components/            # Reusable React components
│   ├── MacroCard.tsx      # Display macro information
│   ├── MacroGrid.tsx      # Grid layout for macros
│   ├── MealItem.tsx       # Individual meal display
│   ├── RecentMeals.tsx    # Recent meals list
│   ├── HomeHeader.tsx     # Header component
│   ├── ShareButton.tsx    # Share meal data
│   ├── CopyButton.tsx     # Copy to clipboard
│   └── ReminderToggle.tsx # Notification settings
├── storage/               # Data persistence
│   └── meals.ts           # AsyncStorage operations
├── styles/                # Styling
│   └── global.ts          # Global styles and theme
└── utils/                 # Utility functions
    └── notifications.ts   # Notification setup
```

## Usage

### Adding a Meal

1. Navigate to the "Add Meal" tab
2. Enter the meal name, calories, protein, carbs, and fat
3. Tap "Add Meal" to save

### Viewing Meals

- **Home**: Displays daily totals and recent meals
- **Meals**: Shows all meals logged in the app

### Managing Reminders

- Use the reminder toggle in the app to enable/disable daily notifications
- Notifications are saved and persist across sessions

### Sharing Data

- Tap the share button to export meal information
- Use the copy button to copy meal details to the clipboard

## Configuration

### App Configuration

Edit `app.json` to customize:
- App name and slug
- Version
- Icon and splash screen
- Platform-specific settings

### EAS Configuration

Update `eas.json` for EAS build settings if deploying to production.

## Development

### Running on Physical Device

1. Install the Expo Go app from your device's app store
2. Run `npm run start`
3. Scan the QR code with Expo Go

### Building for Production

For iOS:
```bash
eas build --platform ios
```

For Android:
```bash
eas build --platform android
```

## Available Scripts

- `npm run start` - Start the Expo development server
- `npm run android` - Run on Android Emulator
- `npm run ios` - Run on iOS Simulator
- `npm run web` - Run on web (if configured)

## Contributing

Contributions are welcome! Please feel free to submit a pull request.

## License

This project is open source and available under the MIT License.

## Support

For issues or questions, please open an issue on the repository.
