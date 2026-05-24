# Playwright CLI TypeScript Project Rules

## Environment Framework
- Playwright CLI is managed **locally**. Always execute browser actions via terminal scripts using: `npx playwright-cli <command>`
- Test architecture uses TypeScript and `@playwright/test`.

## Automation & Code Conventions
- Use semantic web locators: `page.getByRole()`, `page.getByText()`, `page.getByLabel()`
- Always write web-first assertions: `await expect(page).toBeVisible()`
- Consult `SKILL.md` located in the root directory to recall valid playwright-cli flags.
- You have terminal execution privileges. When asked to run tests or debug, execute `npx playwright test`.