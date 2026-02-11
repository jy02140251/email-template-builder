# Email Template Builder

Build responsive HTML emails with React components.

## Installation

```bash
npm install email-template-builder
```

## Quick Start

```tsx
import { Email, Section, Column, Button, render } from 'email-template-builder';

const WelcomeEmail = ({ name }) => (
  <Email title="Welcome!">
    <Section>
      <Column>
        <h1>Welcome, {name}!</h1>
        <p>Thanks for signing up.</p>
        <Button href="https://example.com/dashboard">
          Get Started
        </Button>
      </Column>
    </Section>
  </Email>
);

// Render to HTML
const html = render(<WelcomeEmail name="John" />);

// Send with any email provider
await sendEmail({
  to: 'john@example.com',
  subject: 'Welcome!',
  html,
});
```

## Components

- `<Email>` - Root wrapper
- `<Section>` - Full-width row
- `<Column>` - Responsive column
- `<Button>` - CTA button
- `<Image>` - Responsive image
- `<Divider>` - Horizontal line
- `<Spacer>` - Vertical spacing

## Preview Server

```bash
# Start preview server
email-preview ./templates

# Open http://localhost:3000
```

## License

MIT