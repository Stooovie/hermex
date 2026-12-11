# 0183. New Chat profile menu

Area: sessions

## Long press on the floating button, not a Menu with a primary action

The floating New Chat capsule keeps `HapticButton` and `SessionListFloatingChatButtonStyle`: the press scale, shadow, haptic and the `isViewingCachedData` dimming all belong to that Button, and converting it to `Menu(content:label:primaryAction:)` — the pattern the Bots inbox uses for its pinned tiles — would drop the press animation the button is recognised by. `SessionNewChatProfileMenu` attaches a `.contextMenu` instead and leaves the button alone.

The modifier renders the button bare when there is no choice to offer, because an empty `contextMenu` still consumes the long press: a profile list that is empty must not turn a hold on New Chat into a hold that does nothing.

## A chosen profile rides PendingNewChatRoute(profileName:)

`createSession(profile:)` already takes a profile and falls back to `activeProfileName` when it is nil, and `PendingNewChatRoute` already carries `profileName` for the "New Chat in <Profile>" App Shortcut (ADR 0074). The menu passes the name and nothing else changes: the chat is created under the picked profile without dialling `profiles/switch`, so the host's active profile — and the profile the next plain tap uses — stays where the user put it.

## No menu below two named profiles

`newChatProfiles` returns nothing in single profile mode, when the server reports one profile, and drops profiles without a `name` (the sidebar picker disables those rows for the same reason). Below two choices a menu would only repeat what the tap does.

## Two homes, two new-chat controls

A Hermes host (the default kind) renders `HermesServerHome` → `HermesSessionListView`, whose New Session button is a `Menu` with `primaryAction`: a toolbar `Menu` costs no styling, so it gets the reliable long-press path. A legacy `hermes-webui` host renders `SessionListView`, whose floating capsule owns its press animation through `SessionListFloatingChatButtonStyle` and therefore keeps the button and hangs the list off a `.contextMenu`. Changing only one of the two ships the feature to half the hosts and looks like nothing happened on the other — the Hermes half is the one most installs actually see.

Lives in: `HermesMobile/Features/SessionList/SessionListView.swift`, `HermesMobile/Features/SessionList/HermesSessionListView.swift`, `HermesMobile/Features/SessionList/SessionListComponents.swift`, `HermesMobile/Features/SessionList/SessionListViewModel.swift`
