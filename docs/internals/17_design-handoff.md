# Design handoff

Back to [internals](README.md).

What the `ezBookkeeping` revamp design contains, complete desktop and mobile screen inventory, coverage matrix mapped to the [roadmap feature IDs](01_roadmap.md#feature-id-scheme), rules an implementation must follow, and items still undecided or not drawn yet. Grounded in [issue #1](https://github.com/Muvazana/ezbookkeeping/issues/1), [08_design-direction.md](08_design-direction.md), and [16_performance-budgets.md](16_performance-budgets.md).

## 1. Source files

| File | Role | Status |
| :--- | :--- | :--- |
| [ezbookkeeping-design-system.figcraft](design/ezbookkeeping-design-system.figcraft) | Canonical design system and interactive prototype | `TBD` (Phase D) |
| [ezbookkeeping-tokens.css](design/ezbookkeeping-tokens.css) | Generated CSS custom properties (`Primitives`, `Theme`, `LayoutScale`) — do not edit by hand | `TBD` (Phase D) |
| [ezbookkeeping-logo.svg](design/ezbookkeeping-logo.svg) | Vector brand mark | `TBD` (Phase D) |

- The `.figcraft` file wins over this page if anything disagrees.
- Raster PNG exports stay out of git (saved locally in `docs/internals/design/_export/`, ignored via `.gitignore`).

## 2. Tokens

`TBD` (filled in Phase D after exporting `ezbookkeeping-tokens.css`).

## 3. Components

`TBD` (filled in Phase D from the FigCraft `Components` page).

## 4. Screen inventory and coverage matrix

Verified from `src/router/desktop.ts`, `src/router/mobile.ts`, `src/views/desktop/**` (**88** `.vue` files), and `src/views/mobile/**` (**54** `.vue` files) on the `v2.2.0` baseline. Shared logic base classes live under `src/views/base/**` (**34** `.ts` files) and are not shadowed visually.

State legend: `N` = normal, `E` = empty, `L` = loading/skeleton, `Er` = error, `O` = offline, `D` = dark mode, `RTL` = right-to-left mirror.

### 4.1 Desktop screens and dialogs (`src/views/desktop/**`)

| Screen / Dialog | Route | Feature ID | States to design | Upstream view path | FigCraft frame |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Login | `/login` | `AU` | N, L, Er, D | `src/views/desktop/LoginPage.vue` | `TBD` |
| Sign up | `/signup` | `AU` | N, L, Er | `src/views/desktop/SignupPage.vue` | `TBD` |
| Verify email | `/verify_email` | `AU` | N, L, Er | `src/views/desktop/VerifyEmailPage.vue` | `TBD` |
| Forget password | `/forgetpassword` | `AU` | N, L, Er | `src/views/desktop/ForgetPasswordPage.vue` | `TBD` |
| Reset password | `/resetpassword` | `AU` | N, L, Er | `src/views/desktop/ResetPasswordPage.vue` | `TBD` |
| OAuth2 callback | `/oauth2_callback` | `AU` | L, Er | `src/views/desktop/OAuth2CallbackPage.vue` | `TBD` |
| Unlock (App Lock) | `/unlock` | `AU` | N, Er | `src/views/desktop/UnlockPage.vue` | `TBD` |
| Home / overview | `/` | `HM` | N, E, L, Er, O, D, RTL | `src/views/desktop/HomePage.vue` | `TBD` |
| Overview dashboard container | (embedded in `/`) | `HM` | N, E, L | `src/views/desktop/overview/OverviewDashboard.vue` | `TBD` |
| Overview widget wrapper & header | (embedded) | `HM` | N, L, Er | `src/views/desktop/overview/OverviewWidget.vue`, `src/views/desktop/overview/widgets/OverviewWidgetHeader.vue` | `TBD` |
| Overview layout editor | `/overview/edit` | `HM` | N, E, L | `src/views/desktop/overview/LayoutEditorPage.vue` | `TBD` |
| Add widget dialog | (dialog) | `HM` | N | `src/views/desktop/overview/dialogs/AddWidgetDialog.vue` | `TBD` |
| Widget settings dialog | (dialog) | `HM` | N | `src/views/desktop/overview/dialogs/WidgetSettingsDialog.vue` | `TBD` |
| Widget: Asset summary | (widget) | `HM` | N, E, L | `src/views/desktop/overview/widgets/AssetSummaryWidget.vue` | `TBD` |
| Widget: Account balance list | (widget) | `HM` | N, E, L | `src/views/desktop/overview/widgets/AccountBalanceListWidget.vue` | `TBD` |
| Widget: Account unreconciled transactions | (widget) | `HM` | N, E, L | `src/views/desktop/overview/widgets/AccountUnreconciledTransactionsWidget.vue` | `TBD` |
| Widget: Period income & expense | (widget) | `HM` | N, E, L | `src/views/desktop/overview/widgets/PeriodIncomeExpenseWidget.vue` | `TBD` |
| Widget: Period net income & savings rate | (widget) | `HM` | N, E, L | `src/views/desktop/overview/widgets/PeriodNetIncomeAndSavingsRateWidget.vue` | `TBD` |
| Widget: Monthly expense overview | (widget) | `HM` | N, E, L | `src/views/desktop/overview/widgets/MonthlyExpenseOverviewWidget.vue` | `TBD` |
| Widget: Monthly expense progress | (widget) | `HM` | N, E, L | `src/views/desktop/overview/widgets/MonthlyExpenseProgressWidget.vue` | `TBD` |
| Widget: Expense category ranking | (widget) | `HM` | N, E, L | `src/views/desktop/overview/widgets/ExpenseCategoryRankingWidget.vue` | `TBD` |
| Widget: Income & expense trend | (widget) | `HM` | N, E, L | `src/views/desktop/overview/widgets/IncomeExpenseTrendWidget.vue` | `TBD` |
| Widget: Net assets trend | (widget) | `HM` | N, E, L | `src/views/desktop/overview/widgets/NetAssetsTrendWidget.vue` | `TBD` |
| Widget: Recent transactions | (widget) | `HM` | N, E, L | `src/views/desktop/overview/widgets/RecentTransactionsWidget.vue` | `TBD` |
| Widget: Transaction calendar | (widget) | `HM` | N, E, L | `src/views/desktop/overview/widgets/TransactionCalendarWidget.vue` | `TBD` |
| Widget: Transaction calendar heatmap | (widget) | `HM` | N, E, L | `src/views/desktop/overview/widgets/TransactionCalendarHeatmapWidget.vue` | `TBD` |
| Transaction list | `/transaction/list` | `TL` | N, E, L, Er, O, D | `src/views/desktop/transactions/ListPage.vue` | `TBD` |
| Transaction add/edit dialog | (dialog) | `TE` | N, L, Er, D | `src/views/desktop/transactions/list/dialogs/EditDialog.vue` | `TBD` |
| Transaction batch add dialog | (dialog) | `TE` | N, Er | `src/views/desktop/transactions/list/dialogs/BatchAddDialog.vue` | `TBD` |
| AI image recognition dialog | (dialog) | `TE` | N, L, Er | `src/views/desktop/transactions/list/dialogs/AIImageRecognitionDialog.vue` | `TBD` |
| Import dialog (wizard shell) | (dialog) | `IM` | N, L, Er | `src/views/desktop/transactions/import/ImportDialog.vue` | `TBD` |
| Import tab: Check data | (tab) | `IM` | N, E, Er | `src/views/desktop/transactions/import/tabs/ImportTransactionCheckDataTab.vue` | `TBD` |
| Import tab: Define column | (tab) | `IM` | N | `src/views/desktop/transactions/import/tabs/ImportTransactionDefineColumnTab.vue` | `TBD` |
| Import tab: Execute custom script | (tab) | `IM` | N, Er | `src/views/desktop/transactions/import/tabs/ImportTransactionExecuteCustomScriptTab.vue` | `TBD` |
| Import tab: Recognize images | (tab) | `IM` | N, L, Er | `src/views/desktop/transactions/import/tabs/ImportTransactionRecognizeImagesTab.vue` | `TBD` |
| Import dialog: Batch apply rules | (dialog) | `IM` | N | `src/views/desktop/transactions/import/dialogs/BatchApplyRulesDialog.vue` | `TBD` |
| Import dialog: Batch create | (dialog) | `IM` | N | `src/views/desktop/transactions/import/dialogs/BatchCreateDialog.vue` | `TBD` |
| Import dialog: Batch replace | (dialog) | `IM` | N | `src/views/desktop/transactions/import/dialogs/BatchReplaceDialog.vue` | `TBD` |
| Accounts list | `/account/list` | `AC` | N, E, L, Er, D | `src/views/desktop/accounts/ListPage.vue` | `TBD` |
| Account edit dialog | (dialog) | `AC` | N, Er | `src/views/desktop/accounts/list/dialogs/EditDialog.vue` | `TBD` |
| Account reconciliation statement dialog | (dialog) | `AC` | N, E, L | `src/views/desktop/accounts/list/dialogs/ReconciliationStatementDialog.vue` | `TBD` |
| Account move all transactions dialog | (dialog) | `AC` | N, Er | `src/views/desktop/accounts/list/dialogs/MoveAllTransactionsDialog.vue` | `TBD` |
| Account clear all transactions dialog | (dialog) | `AC` | N, Er | `src/views/desktop/accounts/list/dialogs/ClearAllTransactionsDialog.vue` | `TBD` |
| Statistics & analysis | `/statistics/transaction` | `ST` | N, E, L, Er, D | `src/views/desktop/statistics/TransactionPage.vue` | `TBD` |
| Insights explorer | `/insights/explorer` | `ST` | N, E, L, Er | `src/views/desktop/insights/ExplorerPage.vue` | `TBD` |
| Explorer tab: Query | (tab) | `ST` | N | `src/views/desktop/insights/tabs/ExplorerQueryTab.vue` | `TBD` |
| Explorer tab: Chart | (tab) | `ST` | N, E, L | `src/views/desktop/insights/tabs/ExplorerChartTab.vue` | `TBD` |
| Explorer tab: Data table | (tab) | `ST` | N, E | `src/views/desktop/insights/tabs/ExplorerDataTableTab.vue` | `TBD` |
| Explorer tab: Editable data table | (tab) | `ST` | N, E | `src/views/desktop/insights/tabs/ExplorerEditableDataTableTab.vue` | `TBD` |
| Explorer dialog: Transaction list | (dialog) | `ST` | N, E | `src/views/desktop/insights/dialogs/TransactionListDialog.vue` | `TBD` |
| Explorer dialog: Display order | (dialog) | `ST` | N | `src/views/desktop/insights/dialogs/ExplorerChangeDisplayOrderDialog.vue` | `TBD` |
| Explorer dialog: Batch delete | (dialog) | `ST` | N | `src/views/desktop/insights/dialogs/BatchDeleteDialog.vue` | `TBD` |
| Explorer dialog: Batch update account | (dialog) | `ST` | N | `src/views/desktop/insights/dialogs/BatchUpdateAccountDialog.vue` | `TBD` |
| Explorer dialog: Batch update category | (dialog) | `ST` | N | `src/views/desktop/insights/dialogs/BatchUpdateCategoryDialog.vue` | `TBD` |
| Explorer dialog: Batch update tags | (dialog) | `ST` | N | `src/views/desktop/insights/dialogs/BatchUpdateTagsDialog.vue` | `TBD` |
| Settings layout shell | (nested layout) | `NV`, `SE` | N | `src/views/desktop/settings/SettingsPageLayout.vue` | `TBD` |
| Categories list | `/category/list` | `CT` | N, E, L, Er | `src/views/desktop/categories/ListPage.vue` | `TBD` |
| Category edit dialog | (dialog) | `CT` | N, Er | `src/views/desktop/categories/list/dialogs/EditDialog.vue` | `TBD` |
| Category preset dialog | (dialog) | `CT` | N | `src/views/desktop/categories/list/dialogs/PresetDialog.vue` | `TBD` |
| Tags & tag groups list | `/tag/list` | `CT` | N, E, L | `src/views/desktop/tags/ListPage.vue` | `TBD` |
| Tag group display order dialog | (dialog) | `CT` | N | `src/views/desktop/tags/dialog/TagGroupChangeDisplayOrderDialog.vue` | `TBD` |
| Templates list | `/template/list` | `CT` | N, E, L | `src/views/desktop/templates/ListPage.vue` | `TBD` |
| Scheduled transactions list | `/schedule/list` | `SC` | N, E, L | `src/views/desktop/schedules/ListPage.vue` | `TBD` |
| Custom icons list | `/custom_icon/list` | `SC` | N, E, L | `src/views/desktop/customicons/ListPage.vue` | `TBD` |
| Custom icon upload dialog | (dialog) | `SC` | N, Er | `src/views/desktop/customicons/dialogs/UploadDialog.vue` | `TBD` |
| Import presets list | `/presets/import/list` | `SC` | N, E, L | `src/views/desktop/presets/ImportPresetsListPage.vue` | `TBD` |
| Import preset edit dialog | (dialog) | `SC` | N, Er | `src/views/desktop/presets/dialogs/ImportPresetEditDialog.vue` | `TBD` |
| Exchange rates list | `/exchange_rate` | `SC` | N, E, L, Er | `src/views/desktop/exchangerates/ListPage.vue` | `TBD` |
| Exchange rate update dialog | (dialog) | `SC` | N, Er | `src/views/desktop/exchangerates/list/dialogs/UpdateDialog.vue` | `TBD` |
| User basic settings (profile) | `/settings/user/basic` | `SE` | N, L, Er | `src/views/desktop/users/UserBasicSettingPage.vue` | `TBD` |
| User security settings (password, passkeys, sessions, OAuth) | `/settings/user/security` | `SE` | N, L, Er | `src/views/desktop/users/UserSecuritySettingPage.vue` | `TBD` |
| Unlink third-party login dialog | (dialog) | `SE` | N | `src/views/desktop/users/settings/dialogs/UnlinkThirdPartyLoginDialog.vue` | `TBD` |
| Generate API token dialog | (dialog) | `SE` | N | `src/views/desktop/users/settings/dialogs/UserGenerateTokenDialog.vue` | `TBD` |
| Two-factor authentication (2FA) | `/settings/user/two_factor` | `SE` | N, L, Er | `src/views/desktop/users/TwoFactorAuthPage.vue` | `TBD` |
| Data management (export, import trigger, clear) | `/settings/user/data_management` | `IM`, `SE` | N, L, Er | `src/views/desktop/users/DataManagementPage.vue` | `TBD` |
| Preferences settings | `/settings/preferences` | `SE`, `TK`, `IN` | N | `src/views/desktop/settings/PreferencesSettingsPage.vue` | `TBD` |
| Application lock settings | `/settings/application_lock` | `SE`, `AU` | N | `src/views/desktop/settings/ApplicationLockPage.vue` | `TBD` |
| Statistics settings | `/settings/statistics` | `SE`, `ST` | N | `src/views/desktop/settings/StatisticsSettingPage.vue` | `TBD` |
| Cloud sync settings | `/settings/cloud_sync` | `SE` | N, Er | `src/views/desktop/settings/ApplicationCloudSyncSettingsPage.vue` | `TBD` |
| Browser cache settings | `/settings/browser_cache` | `SE`, `PF` | N | `src/views/desktop/settings/BrowserCacheSettingPage.vue` | `TBD` |
| Developer tools settings | `/settings/developer_tools` | `SE` | N | `src/views/desktop/settings/DeveloperToolsPage.vue` | `TBD` |
| Account/category display order dialog | (dialog) | `SE` | N | `src/views/desktop/settings/dialogs/AccountCategoryDisplayOrderDialog.vue` | `TBD` |
| Chart color scheme dialog | (dialog) | `SE`, `TK` | N | `src/views/desktop/settings/dialogs/ChartColorSchemeDialog.vue` | `TBD` |
| About dialog | (dialog) | `RL` | N | `src/views/desktop/common/dialogs/AboutDialog.vue` | `TBD` |
| Account filter settings dialog | (dialog) | `TL`, `ST` | N | `src/views/desktop/common/dialogs/AccountFilterSettingsDialog.vue` | `TBD` |
| Category filter settings dialog | (dialog) | `TL`, `ST` | N | `src/views/desktop/common/dialogs/CategoryFilterSettingsDialog.vue` | `TBD` |
| Transaction tag filter settings dialog | (dialog) | `TL`, `ST` | N | `src/views/desktop/common/dialogs/TransactionTagFilterSettingsDialog.vue` | `TBD` |

### 4.2 Mobile screens and widgets (`src/views/mobile/**`)

| Screen / Popup | Route | Feature ID | States to design | Upstream view path | FigCraft frame |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Login | `/login` | `AU` | N, L, Er, D | `src/views/mobile/LoginPage.vue` | `TBD` |
| Sign up | `/signup` | `AU` | N, L, Er | `src/views/mobile/SignupPage.vue` | `TBD` |
| Unlock (App Lock) | `/unlock` | `AU` | N, Er | `src/views/mobile/UnlockPage.vue` | `TBD` |
| Home / overview | `/` | `HM` | N, E, L, Er, O, D, RTL | `src/views/mobile/HomePage.vue` | `TBD` |
| Overview dashboard container | (embedded in `/`) | `HM` | N, E, L | `src/views/mobile/overview/OverviewDashboard.vue` | `TBD` |
| Overview widget wrapper | (embedded) | `HM` | N, L | `src/views/mobile/overview/OverviewWidget.vue` | `TBD` |
| Overview layout editor | `/settings/overview_layout` | `HM` | N, E | `src/views/mobile/overview/LayoutEditorPage.vue` | `TBD` |
| Widget settings popup | (popup) | `HM` | N | `src/views/mobile/overview/WidgetSettingsPopup.vue` | `TBD` |
| Widget: Add transaction button | (widget) | `HM`, `TE` | N | `src/views/mobile/overview/widgets/AddTransactionButtonWidget.vue` | `TBD` |
| Widget: Asset summary | (widget) | `HM` | N, E, L | `src/views/mobile/overview/widgets/AssetSummaryWidget.vue` | `TBD` |
| Widget: Account balance list | (widget) | `HM` | N, E, L | `src/views/mobile/overview/widgets/AccountBalanceListWidget.vue` | `TBD` |
| Widget: Account unreconciled transactions | (widget) | `HM` | N, E, L | `src/views/mobile/overview/widgets/AccountUnreconciledTransactionsWidget.vue` | `TBD` |
| Widget: Period income & expense | (widget) | `HM` | N, E, L | `src/views/mobile/overview/widgets/PeriodIncomeExpenseWidget.vue` | `TBD` |
| Widget: Period net income & savings rate | (widget) | `HM` | N, E, L | `src/views/mobile/overview/widgets/PeriodNetIncomeAndSavingsRateWidget.vue` | `TBD` |
| Widget: Monthly expense overview | (widget) | `HM` | N, E, L | `src/views/mobile/overview/widgets/MonthlyExpenseOverviewWidget.vue` | `TBD` |
| Widget: Monthly expense progress | (widget) | `HM` | N, E, L | `src/views/mobile/overview/widgets/MonthlyExpenseProgressWidget.vue` | `TBD` |
| Widget: Expense category ranking | (widget) | `HM` | N, E, L | `src/views/mobile/overview/widgets/ExpenseCategoryRankingWidget.vue` | `TBD` |
| Widget: Recent transactions | (widget) | `HM` | N, E, L | `src/views/mobile/overview/widgets/RecentTransactionsWidget.vue` | `TBD` |
| Widget: Transaction calendar | (widget) | `HM` | N, E, L | `src/views/mobile/overview/widgets/TransactionCalendarWidget.vue` | `TBD` |
| Transaction list | `/transaction/list` | `TL` | N, E, L, Er, O, D | `src/views/mobile/transactions/ListPage.vue` | `TBD` |
| Transaction amount filter | `/transaction/filter/amount` | `TL` | N | `src/views/mobile/transactions/AmountFilterPage.vue` | `TBD` |
| Transaction add / edit / detail / template add & edit | `/transaction/add`, `/edit`, `/detail`, `/template/add`, `/template/edit` | `TE`, `CT` | N, L, Er, D | `src/views/mobile/transactions/EditPage.vue` | `TBD` |
| Accounts list | `/account/list` | `AC` | N, E, L, Er, D | `src/views/mobile/accounts/ListPage.vue` | `TBD` |
| Account add / edit | `/account/add`, `/account/edit` | `AC` | N, Er | `src/views/mobile/accounts/EditPage.vue` | `TBD` |
| Account reconciliation statement | `/account/reconciliation_statements` | `AC` | N, E, L | `src/views/mobile/accounts/ReconciliationStatementPage.vue` | `TBD` |
| Account move all transactions | `/account/move_all_transactions` | `AC` | N, Er | `src/views/mobile/accounts/MoveAllTransactionsPage.vue` | `TBD` |
| Statistics & analysis | `/statistic/transaction` | `ST` | N, E, L, Er, D | `src/views/mobile/statistics/TransactionPage.vue` | `TBD` |
| Statistics settings | `/statistic/settings` | `ST`, `SE` | N | `src/views/mobile/statistics/SettingsPage.vue` | `TBD` |
| Categories overview (all types) | `/category/all` | `CT` | N | `src/views/mobile/categories/AllPage.vue` | `TBD` |
| Categories list | `/category/list` | `CT` | N, E, L | `src/views/mobile/categories/ListPage.vue` | `TBD` |
| Category add / edit | `/category/add`, `/category/edit` | `CT` | N, Er | `src/views/mobile/categories/EditPage.vue` | `TBD` |
| Category presets | `/category/preset` | `CT` | N | `src/views/mobile/categories/PresetPage.vue` | `TBD` |
| Tags list | `/tag/list` | `CT` | N, E, L | `src/views/mobile/tags/ListPage.vue` | `TBD` |
| Tag groups list | `/tag/group/list` | `CT` | N, E, L | `src/views/mobile/tags/GroupListPage.vue` | `TBD` |
| Templates list | `/template/list` | `CT` | N, E, L | `src/views/mobile/templates/ListPage.vue` | `TBD` |
| Scheduled transactions list | `/schedule/list` | `SC` | N, E, L | `src/views/mobile/schedules/ListPage.vue` | `TBD` |
| Exchange rates list | `/exchange_rates` | `SC` | N, E, L, Er | `src/views/mobile/exchangerates/ListPage.vue` | `TBD` |
| Exchange rate update | `/exchange_rates/update` | `SC` | N, Er | `src/views/mobile/exchangerates/UpdatePage.vue` | `TBD` |
| Settings hub | `/settings` | `NV`, `SE` | N, D | `src/views/mobile/SettingsPage.vue` | `TBD` |
| Text size settings (7 sizes) | `/settings/textsize` | `SE`, `A11` | N (show Small & XXXXLarge) | `src/views/mobile/settings/TextSizeSettingsPage.vue` | `TBD` |
| Preferences settings | `/settings/preferences` | `SE`, `TK`, `IN` | N | `src/views/mobile/settings/PreferencesSettingsPage.vue` | `TBD` |
| Chart color scheme settings | `/settings/chart_color_scheme` | `SE`, `TK` | N | `src/views/mobile/settings/ChartColorSchemeSettingsPage.vue` | `TBD` |
| Account/category display order | `/settings/account_category_display_order` | `SE` | N | `src/views/mobile/settings/AccountCategoryDisplayOrderSettingsPage.vue` | `TBD` |
| Cloud sync settings | `/settings/sync` | `SE` | N, Er | `src/views/mobile/settings/ApplicationCloudSyncSettingsPage.vue` | `TBD` |
| Browser cache settings | `/settings/browser_caches` | `SE`, `PF` | N | `src/views/mobile/settings/BrowserCacheSettingPage.vue` | `TBD` |
| Account filter settings | `/settings/filter/account` | `TL`, `ST` | N | `src/views/mobile/settings/AccountFilterSettingsPage.vue` | `TBD` |
| Category filter settings | `/settings/filter/category` | `TL`, `ST` | N | `src/views/mobile/settings/CategoryFilterSettingsPage.vue` | `TBD` |
| Transaction tag filter settings | `/settings/filter/tag` | `TL`, `ST` | N | `src/views/mobile/settings/TransactionTagFilterSettingsPage.vue` | `TBD` |
| Application lock settings | `/app_lock` | `SE`, `AU` | N | `src/views/mobile/ApplicationLockPage.vue` | `TBD` |
| User profile | `/user/profile` | `SE` | N, L, Er | `src/views/mobile/users/UserProfilePage.vue` | `TBD` |
| Two-factor authentication (2FA) | `/user/2fa` | `SE` | N, L, Er | `src/views/mobile/users/TwoFactorAuthPage.vue` | `TBD` |
| Active sessions list | `/user/sessions` | `SE` | N, E, L | `src/views/mobile/users/SessionListPage.vue` | `TBD` |
| Data management (export, clear) | `/user/data/management` | `IM`, `SE` | N, L, Er | `src/views/mobile/users/DataManagementPage.vue` | `TBD` |
| About | `/about` | `RL` | N | `src/views/mobile/AboutPage.vue` | `TBD` |

## 5. Implementation rules

- Performance budgets and rendering/motion rules: [16_performance-budgets.md](16_performance-budgets.md).
- Data safety: no schema change, no API contract change, preserve browser storage keys and shapes.
- Accessibility: WCAG 2.2 AA contrast (`>= 4.5:1` text, `>= 3:1` UI), `>= 44 × 44 px` touch targets on mobile, `>= 24 × 24 px` on desktop, visible focus rings, tabular numerals on amounts, non-color sign/icon indicators for income/expense/transfer.
- Preserved user settings: amount color presets, 7 mobile font sizes, Light/Dark/Auto themes, RTL mirroring, 24 locales (+40% text headroom), configurable overview layout.
- UI stack: Vuetify 4 components on desktop, Framework7 9 components on mobile; no new runtime JS library.

## 6. Not drawn yet

`TBD` (updated in Phase E after FigCraft completion).

## 7. Undecided

`TBD` (updated in Phase E).
