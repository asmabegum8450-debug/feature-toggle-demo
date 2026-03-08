# Feature Toggle Demo

This project demonstrates conditional rendering in React using props.

## Component
FeatureToggle.jsx

Props:
- isEnabled (boolean)
- featureName (string)

## Behavior
If the feature is enabled, the component displays the feature name.

If the feature is disabled, the component displays:
Feature [featureName] is disabled.

## Test Cases

Normal cases:
- Dark Mode (enabled)
- Chat Support (disabled)
- Notifications (enabled)

Edge cases:
- Empty feature name
- Numeric feature name
- Very long feature name

## Run the Project

Install dependencies:

npm install

Start development server:

npm run dev
