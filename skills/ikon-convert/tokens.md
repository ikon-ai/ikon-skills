# shadcn to IKON: tokens and components

shadcn and IKON share most token names, because both grew from the same vocabulary, and the shared
names mean the same thing. The exceptions are the brand colour, which shadcn calls `primary` and
IKON calls `brand`, and the page surface, which IKON calls `primary`. A shadcn button copied as
written paints the page colour on the page.

## Colour tokens

| shadcn class | Write in IKON | Note |
|---|---|---|
| `bg-primary` (the brand button fill) | `bg-brand-solid` | In IKON `bg-primary` is the page surface. |
| `text-primary-foreground` (text on the brand fill) | `text-primary-on-brand` | |
| `hover:bg-primary/90` | `hover:bg-brand-solid-hover` | |
| `text-primary` (brand-coloured text, links) | `text-brand-secondary` | In IKON `text-primary` is the reading colour. |
| `border-primary` (a brand border) | `border-brand` | In IKON `border-primary` is a legacy neutral border, one step stronger than the `border-secondary` hairline in light mode and the same colour in dark. |
| `ring-primary`, `focus-visible:ring-ring` | `ring-brand`, `focus-visible:ring-ring` | |
| `bg-background`, `text-foreground` | same | |
| `bg-card`, `text-card-foreground` | same | |
| `bg-popover`, `text-popover-foreground` | same | |
| `bg-muted`, `text-muted-foreground` | same | |
| `bg-secondary`, `text-secondary-foreground` | same, after reading the export's `--secondary` | A quiet surface in stock shadcn. IKON's `text-secondary-foreground` is a mid grey in the light scheme, not shadcn's near-black. Some exports make it an accent text colour (a navy at 20% lightness). IKON's `text-secondary` and `border-secondary` are a grey text tier and the hairline, so they would silently turn that navy grey. Write such a colour as a fixed palette class where it is used. |
| `bg-accent`, `text-accent-foreground` | same | The hover surface of menu items in shadcn; check the rendered hover state. |
| `bg-destructive`, `text-destructive-foreground` | same, or `bg-error-solid` with `text-primary-on-brand` | |
| `text-destructive` | same, or `text-error-primary` | |
| `border-border`, `border` with no colour | `border-secondary` | The neutral hairline. |
| `animate-spin` | same, or `view.Spinner` | |
| `animate-pulse`, `animate-ping` | same | |
| `border-input` | same | |
| `text-foreground/60`, `text-muted-foreground/70` on small text | `text-tertiary` or `text-muted-foreground` at full strength | Reduced-opacity small text fails contrast; the `styling-and-motion` guide's AA rule. |

A colour that comes from the data (a tag's hex stored per row) is built per row as `$"bg-[{tag.Hex}]"`; IKON013 flags a hex class but only as an Info hint.

The shadcn HSL variables in `index.css` are the palette behind these names: `--primary: 222 47% 11%`
in a Tailwind v3 export, `--color-primary: hsl(222 47% 11%)` inside `@theme` in a v4 one, and in
Replit's workspace layout an `@theme inline` block that maps `--color-primary` to `hsl(var(--primary))`
and keeps the HSL values in `:root`. Map them into `IkonTheme`: `--primary` to `["primary"]` (the
brand colour), `--background` and `--foreground` to `["background"]` and `["foreground"]`, `--radius`
to the per-rung keys `["rounded-lg"]`, `["rounded-md"]` and `["rounded-sm"]` (shadcn's `--radius` is
its `lg` rung, while IKON's `["radius"]` sets `rounded-md` and scales the rest from it), the font to
`font-heading` and `font-body`. The `.dark` block becomes `DarkMode`,
and an export with one look takes `Mode = ThemeMode.Fixed`. The `theming` guide has the full key
list and the mood cookbook.

## Components

| shadcn | Parallax | Note |
|---|---|---|
| `Button` `variant="default"` | `view.Button([Button.PrimaryMd], ...)` | `size="sm"` and `size="lg"` are the `Sm` and `Lg` constants. |
| `Button` `variant="outline"` / `"ghost"` / `"destructive"` | `Button.OutlineMd` / `Button.GhostMd` / `Button.ErrorMd` | `Button.OutlineErrorMd` for a quiet destructive action. |
| `Card`, `CardHeader`, `CardContent` | `view.Card` with `Card.Default`, `Card.Elevated`, `Card.Subtle` | `contentStyle: ["p-0"]` for edge-to-edge content. |
| `Input`, `Textarea`, `Label` | `view.TextField`, `view.TextArea`, `view.Label` | `label:` renders a visible label; omit it where the design had none. |
| `<Input className="flex-1">`, any component with a layout class on it | `view.TextField(["default", "flex-1"], …)` | A style array replaces the themed default; `"default"` first keeps it under the layout class, so every shadcn `className` goes through this row. Without it an input has no border, `Progress` no track, and a `Sheet` or `Dialog` panel sits under its own overlay. IKON025 and IKON029 report a constant array at build time, and the app log warns during development. |
| A card with buttons inside it, a card in a `Draggable` | a clickable `view.Box` for the card title only; `DndContext(collisionDetection: RectIntersection)` | An inner button's click also fires the card's `onClick:`. A drag starts once the pointer moves 5 px, so a click on a button or a `DropdownMenu` inside a card gets through; keep `activationDistance:` above 0. |
| `Select` | `view.Select` with `SelectOption` | |
| `Checkbox`, `Switch`, `RadioGroup`, `Slider` | the same names on `view` | `bind:` is the two-way form. |
| `Dialog`, `AlertDialog` | `view.Dialog`, `view.AlertDialog` | |
| `Sheet` | `view.Sheet(["default", "sm:max-w-[460px]"], side: Side.Right, …)` | A side panel; `view.Drawer` is the bottom drawer with a handle, which can hold the nav on a phone. A style array without `"default"` drops the panel's positioning and the overlay swallows its clicks. The panel does not bound a `ScrollArea` inside it, so a footer below one overlaps the body: let the panel itself scroll. |
| `Popover`, `Tooltip`, `HoverCard` | the same names on `view` | |
| `DropdownMenu` | `view.DropdownMenu` | |
| `Command` (command palette) | the `command-palette-jump` pattern | |
| `Tabs` | `view.Tabs` | The list is drawn from `TabItem`s, whose labels are text. A tab list with extra content in its column (a preview beside vertical tabs) is a rail of buttons over a `ClientReactive<string>`. |
| `Accordion`, `Collapsible` | `view.AccordionSingle` with its items, `view.Collapsible` | |
| `Table` | `view.Table` with `view.TableRow` | A `TableRow` takes `onClick:`. |
| `Badge` | `view.Badge` | |
| `Avatar` | `view.Avatar` | |
| `Progress` | `view.Progress` | |
| `Skeleton` | the `Skeleton.*` tokens | Render while loading, never an empty state. |
| `Alert` | the `Alert.*` tokens | |
| `Separator` | `view.Separator` | |
| `ScrollArea` | `view.ScrollArea` | Inside a bounded parent (`flex-1 min-h-0`), never a page the browser scrolls. |
| `Toaster`, `useToast` | a `Toasts` field with `view.ToastHost` | `_toasts.Success(…)` from a handler; the `toast-notifications` pattern. |
| `Calendar`, `DatePicker` | `view.Calendar`, `view.DatePicker`, `view.TimePicker` | |
| date-fns `format(d, "EEEE, d MMMM")` | `view.ViewerTime(utc, "dddd, d MMMM")` | .NET letters: `EEEE` is `dddd`, `EEE` `ddd`, `a` `tt`; `do` has none. .NET prints a letter it does not know as itself, so `EEEE` shows as "EEEE". |
| `Carousel` | `view.Carousel` | |
| `Breadcrumb` | `view.Breadcrumb` | |
| `Form` (react-hook-form, zod) | the `form-field-discipline` pattern | Validation is a method on the server; the zod schema's rules move into it. |
| Recharts `BarChart`, `LineChart`, `PieChart` | `view.BarChart`, `view.LineChart`, `view.PieChart` | With no `theme:` a chart follows the app theme, light and dark. |
| `Sonner` toasts | a `Toasts` field with `view.ToastHost` | |
| `cn()` and `class-variance-authority` | a style array | Variants are constants; conditional classes are conditional elements in the array. |

## Mantine, which Replit's classic template ships beside shadcn

An export whose pages import `@mantine/core` renders Mantine, whatever is left unused in
`components/ui/`. The rows above hold for the shared names (`Modal` is `view.Dialog`, `Tabs`,
`Badge`, `Avatar`, `Progress`, `Tooltip`, `Switch`, `Select`, `Textarea`). The rows below are the
components with no shadcn equivalent.

| Mantine | Parallax | Note |
|---|---|---|
| `Drawer` (a side panel) | `view.Sheet(side: Side.Right, …)` | |
| `notifications.show` | a `Toasts` field with `view.ToastHost` | |
| `ActionIcon`, `ThemeIcon` | `view.Button([Button.GhostMd, Button.Icon], content: v => v.Icon(…))` with `ariaLabel:` | A tinted `ThemeIcon` is `bg-brand-solid/10 rounded-lg` around the icon. |
| `Menu` | `view.DropdownMenu` | |
| `DateInput` | `view.DatePicker` | |
| `NumberInput` | `view.TextField` with the range checked in the method | |
| `Chip.Group` | one `view.Toggle` per chip, or `view.Checkbox` rows | |
| `Rating` | five `view.Button([Button.GhostMd, Button.Icon], …)` stars, each `view.Icon(name: "star", filled: value >= n)` | No rating component. A fill class on the icon does nothing; `filled:` is the flag. |
| `Stepper` | the wizard's own `ClientReactive<int>` step with `view.Progress` | |
| `Indicator` | a `view.Badge` placed over the control | |
| `LoadingOverlay` | `Skeleton.*` while loading, `view.Spinner` on a busy button | Never an empty state while loading. |
| `variant="light"` (a 10% tint with coloured text) | `bg-brand-solid/10 text-brand-secondary` | No token; write the classes. |
| `c="dimmed"` on small text | `text-muted-foreground` at full strength | Mantine's dimmed grey fails AA on white. |

`docs/Ikon.Agentic.Docs/api/` has every signature, and `docs/Ikon.Agentic.Docs/patterns/_index.md`
has the patterns named here.
