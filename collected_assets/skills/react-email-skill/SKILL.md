---
name: react-email-skill
description: Build, integrate, and verify transactional email templates with React Email in a TypeScript application (e.g. with Resend). Use for welcome, verification, password reset, notification, receipt, or contact emails when the project uses React Email.
---

# React Email Skill

Build reliable, accessible transactional HTML emails using React Email components.

## 1. Inspect the Project

Check `package.json` for `react-email` / `@react-email/components` and the mail provider (`resend`, `nodemailer`, etc.), and route all sends through the project's server email service.

## 2. Template Pattern

```tsx
import { Body, Button, Container, Head, Html, Preview, Section, Text } from '@react-email/components';

interface WelcomeEmailProps {
  name: string;
  actionUrl: string;
}

export function WelcomeEmail({ name, actionUrl }: WelcomeEmailProps) {
  return (
    <Html>
      <Head />
      <Preview>Hesabınız hazır — hemen başlayın</Preview>
      <Body style={{ backgroundColor: '#f6f7f9', fontFamily: 'sans-serif' }}>
        <Container style={{ backgroundColor: '#ffffff', padding: '24px', borderRadius: '8px' }}>
          <Text>Merhaba {name},</Text>
          <Section>
            <Button href={actionUrl}>Devam Et</Button>
          </Section>
        </Container>
      </Body>
    </Html>
  );
}
```

## 3. Security, Compatibility & Verification

- Use table-safe layouts and inline styles (avoid CSS Grid, `position: fixed`, or external JS).
- Escape/validate dynamic values; never embed secrets, full tokens in logs, or unvalidated redirect URLs.
- Always provide plain-text fallback (`text` option) alongside rendered HTML and test both light/dark email clients and mobile widths.
