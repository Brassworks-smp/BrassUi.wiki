# API reference

Every public type in brassui, A to Z, with the page that documents it in full. The API pages are generated from the source, so they list every constructor parameter and member; the guide pages explain how to use them.

| Page | Covers |
|---|---|
| [[API-Core]] | Screens, themes and colours |
| [[API-Base]] | The widget base, state, focus, motion and lifecycle |
| [[API-Input]] | Buttons, choices, values, keybinds and inventory grids |
| [[API-Layout]] | Pages, sidebar, nav stack, boxes, flows, forms and scroll views |
| [[API-Surface]] | Windows, panels, dialogs, menus, lists, tables, charts and feedback |
| [[API-Text]] | Fonts, labels, tags, text editing, markdown and code |
| [[API-Media]] | Icons, images, player heads and game content |
| [[API-Quest]] | Quests, quest cards, the quest tree and the quest book |
| [[API-Paint]] | Cards, keycaps, the selection look, swatches and wires |
| [[API-Platform]] | The platform seam, cursors, native drawing and model rendering |
| [[API-Settings]] | The appearance card |
| [[API-Net]] | Actions, state, permissions, the wire codec and skins |
| [[API-Node]] | The node editor, graph model, fields, execution and IO |
| [[API-Dev]] | The inspector and the layout audit |
| [[API-Demo]] | Widget demos and the capture seam |
| [[API-NeoForge]] | The NeoForge host: platform, networking payloads and capture |

## A to Z

| Name | Page | What it is |
|---|---|---|
| `actionButton` | [Net](API-Net#actionbutton) | A `BrassButton` wired to `action`: auth-mirrored, disabled while pending, failed replies toast. Pass `optimistic` to apply the change… |
| `AuthContext` | [Net](API-Net#authcontext) | Who is performing an action, in loader-independent terms. The game server fills `playerId` from the sender's `GameProfile` UUID and… |
| `AuthDecision` | [Net](API-Net#authdecision) | The result of checking an action against a player. |
| `box` | [Core](API-Core#box) |  (in BrassDsl.kt) |
| `BrassAccent` | [Base](API-Base#brassaccent) | A widget accent. A colored accent tints a control's fill (`darkColor`), border/text (`accentColor`), and raised bottom edge… |
| `BrassAccordion` | [Surface](API-Surface#brassaccordion) | Collapsible sections - a settings screen's groups, a details panel, anything that is too much at once. ```kotlin val panel =… |
| `BrassAction` | [Net](API-Net#brassaction) | A named UI action: a payload type, a permission, an optional rate limit, and the server-side handler that runs when the action arrives.… |
| `brassAction` | [Net](API-Net#brassaction) | Declare a server-backed action; registration, authorization and rate limiting all derive from it. (in BrassAction.kt) |
| `BrassActionContext` | [Net](API-Net#brassactioncontext) | What a server-side handler knows about the request: who sent it, and how to push state back to clients. Deliberately small - player… |
| `BrassActionPayload` | [NeoForge](API-NeoForge#brassactionpayload) | Client -> server: "run the action with this BSON input". Carries the protocol `version`. |
| `BrassActionRegistry` | [Net](API-Net#brassactionregistry) | The id -> action index, shared by both sides, plus the per-player rate limiting state. Registration is idempotent: the same action… |
| `BrassActionResult` | [Net](API-Net#brassactionresult) | The outcome of an action, produced server-side and delivered back to the UI thread that sent it. A `Success` may carry a JSON payload… |
| `BrassActions` | [Net](API-Net#brassactions) | Marker interface for action-set objects - pair with the `BrassActionSet` annotation. |
| `BrassActionSet` | [Net](API-Net#brassactionset) |  |
| `BrassActionSets` | [Net](API-Net#brassactionsets) | Loads discovered action-set classes and (as a side effect of their initialisation) registers their actions. This is the only… |
| `BrassAmbientFade` | [Base](API-Base#brassambientfade) | The alpha every widget multiplies into its own while an ancestor frame is animating. Elementa has no notion of an inherited opacity:… |
| `BrassAppScreen` | [Core](API-Core#brassappscreen) |  |
| `brassAsyncAction` | [Net](API-Net#brassasyncaction) | Declare an asynchronous server-backed action. The handler returns a future so slow work (file IO, waiting on another system) never… |
| `BrassAuthorizer` | [Net](API-Net#brassauthorizer) | Decides whether an action may run for the player described by the context. The server is always the source of truth: `BrassNet.dispatch`… |
| `BrassAuthorizers` | [Net](API-Net#brassauthorizers) | The default authorizer: grant when the player's op level meets the action's declared minimum. |
| `BrassAutocomplete` | [Input](API-Input#brassautocomplete) |  |
| `BrassBarChart` | [Surface](API-Surface#brassbarchart) | Values by category - sales per item, kills per player, votes per map, uptime per shard. ```kotlin val chart = BrassBarChart()… |
| `BrassBlock` | [Core](API-Core#brassblock) | The core brassui primitive: a rounded flat rect with a thin concentric border. The border silhouette is drawn as a rounded rect, then… |
| `BrassBlockPreview` | [Media](API-Media#brassblockpreview) | A block rendered as an actual 3D model, at the isometric three-quarter angle `BrassEntity` uses. ```kotlin… |
| `BrassBounds` | [Layout](API-Layout#brassbounds) | Frame geometry that survives the game window being resized. A window dragged to a size and then written back as pixel constraints keeps… |
| `BrassBreakpoint` | [Layout](API-Layout#brassbreakpoint) | Size bands, for a layout that has to work at every GUI scale. Why this exists Both showcase screens clamp by hand - `(parent.getWidth()… |
| `BrassBson` | [Net](API-Net#brassbson) | The binary codec brassnet serialises through: every action input, server state value and action result travels as one BSON document… |
| `BrassButton` | [Input](API-Input#brassbutton) | A keycap `BrassWidget` with a centred label that inherits all the base animation (hover-lift, animated colours, entrance). Give it an… |
| `BrassCanvas` | [Media](API-Media#brasscanvas) | An escape hatch onto the game's own renderer: a widget-shaped rectangle you can draw *anything* into with `GuiGraphics`. `BrassItem` and… |
| `brassCanvas` | [NeoForge](API-NeoForge#brasscanvas) |  (in BrassCanvasDsl.kt) |
| `BrassCard` | [Paint](API-Paint#brasscard) | The card chrome every surface in the toolkit is built from - windows, popups, tables, panels. A card is a drop shadow, a near-black… |
| `BrassChart` | [Surface](API-Surface#brasschart) | One or more series plotted over time - TPS, ping, memory, frame time. ```kotlin val chart = BrassChart(window = 120) val tps =… |
| `BrassChat` | [Surface](API-Surface#brasschat) | A chat box: a scrolling message log with a multi-line composer, in the modern messenger idiom — an avatar beside each author's messages,… |
| `BrassCheckbox` | [Input](API-Input#brasscheckbox) | A checkbox - a small keycap that goes brass and shows a pixel check glyph when ticked. The accent is swapped between… |
| `BrassChips` | [Input](API-Input#brasschips) | A multi-select shown as removable chips - selected filters, applied tags, chosen recipients. ```kotlin val chips = BrassChips(onRemove =… |
| `BrassChrome` | [Base](API-Base#brasschrome) | What a widget's own background looks like. Why this exists `BrassWidget` carried five independent booleans describing one thing -… |
| `BrassChunking` | [Net](API-Net#brasschunking) | Chunking for large BSON byte arrays that must cross the wire as one logical value. NeoForge custom payloads cap out around 1 MB, and a… |
| `BrassClock` | [Base](API-Base#brassclock) | The frame clock - one reading of the wall clock per frame, shared by everything that animates. Why this exists Twelve components had… |
| `BrassCodeView` | [Text](API-Text#brasscodeview) | Read-only syntax-highlighted code with a line-number gutter - a log, a config file, a stack trace, a snippet in a docs panel. ```kotlin… |
| `BrassColorPicker` | [Input](API-Input#brasscolorpicker) | A colour picker, laid out as a single card: a saturation/value square with a live preview swatch beside it, a hue strip below, and an… |
| `BrassColumnScope` | [Core](API-Core#brasscolumnscope) | A small builder over the layout boxes, so a column of controls reads as a column. Why this exists Placing a caption and a rail took six… |
| `BrassCommandPalette` | [Surface](API-Surface#brasscommandpalette) | A fuzzy-search overlay: type a few letters, get the command you meant, press Enter. ```kotlin… |
| `BrassConfirmSlider` | [Input](API-Input#brassconfirmslider) | Hold it down to confirm - for the one action you cannot take back. ```kotlin BrassConfirmSlider("Hold to sell 40,000") {… |
| `BrassContainer` | [Base](API-Base#brasscontainer) | A `UIContainer` that paints something of its own. Why this exists Elementa's `UIContainer.draw` already calls `beforeDraw`, and calling… |
| `BrassContextMenu` | [Surface](API-Surface#brasscontextmenu) | A floating panel of action rows shown at a point (typically on right-click). Row menus get a search field (only when they have more than… |
| `BrassCopyChip` | [Text](API-Text#brasscopychip) | The small copy-to-clipboard chip that sits in the corner of a code surface - the code view, and each fenced block in a markdown… |
| `BrassCull` | [Layout](API-Layout#brasscull) | Visibility culling for content a component paints itself. What Elementa already does - and why the widget-level cull was removed… |
| `BrassCursor` | [Platform](API-Platform#brasscursor) | The mouse cursor the UI wants this frame. Why requests rather than direct sets Widgets draw in tree order, and several can be under the… |
| `BrassDebug` | [Base](API-Base#brassdebug) | Turns silent misuse into a message that says what went wrong. Why this exists Several of the toolkit's rules were documented and… |
| `BrassDemo` | [Demo](API-Demo#brassdemo) | A widget's own showcase: how to build the thing, at what size, on what surface. Why this lives next to the widget The capture pipeline… |
| `BrassDemoBrowser` | [Demo](API-Demo#brassdemobrowser) | The demo browser: pick a widget, drive it yourself, capture what you see. Why capturing is manual There used to be a batch mode: one… |
| `BrassDemoCapture` | [Demo](API-Demo#brassdemocapture) | The seam between the demo browser and whatever can actually render to a file. Why this is an interface and not just code Reading a… |
| `BrassDemoCard` | [Demo](API-Demo#brassdemocard) | The surface a demo sits on: one card, with the widget inset on it. Why every demo gets a card A control captured flush to its own… |
| `BrassDemos` | [Demo](API-Demo#brassdemos) | Every widget that declares a demo, in the order a wiki would introduce them. Why there is still a list Because ordering is editorial and… |
| `BrassDemoSource` | [Demo](API-Demo#brassdemosource) | Implemented by a widget's companion object to declare what the widget's showcase looks like. ```kotlin class BrassToggle(...) :… |
| `BrassDemoStrip` | [Demo](API-Demo#brassdemostrip) | Every declared demo, stacked. The gallery's "Demos" section, and the closest thing the toolkit has to a single answer to "show me… |
| `BrassDemoTile` | [Demo](API-Demo#brassdemotile) | One widget's demo, live, with its title under it. Why the gallery shows the same declarations the browser captures Because otherwise the… |
| `BrassDevLayer` | [Dev](API-Dev#brassdevlayer) | The root the dev overlay hangs from. Its job is to pause `BrassStats` around its own subtree's draw, so the panel, cards and tree rows… |
| `BrassDevMode` | [Dev](API-Dev#brassdevmode) | The toolkit's UI inspector - toggle with Ctrl+Shift+D on any `BrassScreen`. When on, it docks a panel to the right edge and shrinks the… |
| `BrassDevOverlay` | [Dev](API-Dev#brassdevoverlay) | Marker for everything that belongs to the dev overlay rather than the UI being inspected. Two things key off it: `BrassStats.count`… |
| `BrassDevPanel` | [Dev](API-Dev#brassdevpanel) | The docked inspector panel - a fixed strip down the right edge (the main UI is shrunk to make room, Chrome-dev-tools style). Header with… |
| `BrassDismissable` | [Base](API-Base#brassdismissable) | A transient layer floating above a screen - a popup sub-window, a context menu - that Escape should close *before* the screen itself.… |
| `BrassDivider` | [Layout](API-Layout#brassdivider) | A separator rule in the toolkit's grammar: a 1-px recessed groove with a 1-px highlight beside it - the same two-tone bevel the sliders… |
| `BrassDrawScope` | [Base](API-Base#brassdrawscope) | The per-frame drawing state, entered and left as one. Why this exists Three independent global mutables describe "what is happening in… |
| `BrassDropdown` | [Input](API-Input#brassdropdown) | An in-place accordion dropdown: a keycap `field` showing the current label and a chevron that flips when open, and a menu of keycap… |
| `BrassEased` | [Base](API-Base#brasseased) | A float that eases toward a target, frame by frame. Why this exists Every animated control in the toolkit had grown its own copy of the… |
| `BrassEffectIcon` | [Media](API-Media#brasseffecticon) | A status effect: the game's own sprite, with a ring around it counting the remaining duration down. ```kotlin… |
| `BrassEmptyState` | [Surface](API-Surface#brassemptystate) | What a list shows when it has nothing to show: an icon, a line of explanation, and optionally the one action that would fix it.… |
| `BrassEntity` | [Media](API-Media#brassentity) | A framed entity preview - the inventory's player model, for any living entity. ```kotlin BrassEntity("minecraft:allay", followCursor =… |
| `BrassEntrance` | [Base](API-Base#brassentrance) | When a widget appearing for the first time is allowed to play its entrance. Without this, "first time drawn" was the trigger - and a… |
| `BrassFlow` | [Layout](API-Layout#brassflow) | A flexbox-style wrapping row (CSS `flex-wrap: wrap`). Children are laid out left to right at their natural width and pushed onto a new… |
| `BrassFocus` | [Base](API-Base#brassfocus) | Keyboard focus: who has it, how it moves, and what activates. Why this exists The toolkit had no focus model at all.… |
| `BrassFocusable` | [Base](API-Base#brassfocusable) | A component that can take keyboard focus. Implement it to join the Tab order. The default implementations make a plain widget behave… |
| `BrassFont` | [Text](API-Text#brassfont) | Immediate-mode text drawing for the Re* widgets — a thin shim over Elementa's `UIComponent` font provider so a widget can paint (and… |
| `BrassForm` | [Layout](API-Layout#brassform) | A scrolling stack of labelled rows, built with a small chaining API and readable back by caption. Why this is not part of `BrassPopup`… |
| `BrassForwardingTheme` | [Core](API-Core#brassforwardingtheme) | A `BrassTheme` that takes its primitive roles from another theme, so a subclass only has to state what it actually changes. Why this… |
| `BrassFrame` | [Base](API-Base#brassframe) | A window-like frame that responds to the standard window shortcuts. Implemented by `BrassWindow` and `BrassPopup`; `BrassScreen` finds… |
| `BrassFrameAnim` | [Base](API-Base#brassframeanim) | The open / close animation shared by `BrassWindow` and `BrassPopup` - a frame pops open from slightly under size and fades in, and… |
| `BrassFrameBase` | [Surface](API-Surface#brassframebase) | Everything a window-like frame does, in one place: chrome, drag, collapse, maximize, resize and the open/close animation. Why this… |
| `BrassFuzzy` | [Text](API-Text#brassfuzzy) | Subsequence matching with a score - "does this candidate contain the query's letters in order, and how well". Used by… |
| `BrassGif` | [NeoForge](API-NeoForge#brassgif) | Writing an animated, transparent GIF, using the encoder already in the JDK. Transparency GIF's transparency is one bit — a pixel is… |
| `BrassGrid` | [Layout](API-Layout#brassgrid) | A weighted grid: children flow left to right into columns whose widths are shares of the container, wrapping to a new row every… |
| `BrassHBox` | [Layout](API-Layout#brasshbox) | A horizontal row: children are appended left to right with an even `gap`, and the box sizes itself to what it holds. The counterpart to… |
| `BrassIconButton` | [Input](API-Input#brassiconbutton) | A keycap with a leading pixel `icon` and a label beside it. The icon sits at the left padding; the label follows, optionally centred in… |
| `BrassIcons` | [Media](API-Media#brassicons) | The toolkit's icon set: a sprite sheet at `assets/brassui/textures/gui/icons.png` with an accompanying `icons.json` naming each sprite's… |
| `BrassIconSheet` | [Media](API-Media#brassiconsheet) |  |
| `BrassImage` | [Media](API-Media#brassimage) | An image loaded from a URL, a local file or a classpath resource, with a skeleton placeholder while it is in flight. ```kotlin… |
| `BrassImageLoader` | [Media](API-Media#brassimageloader) | Shared fetch-and-decode for `BrassImage`: one request per source for the life of the process, on a small pool of daemon threads. Kept… |
| `BrassInert` | [Base](API-Base#brassinert) |  |
| `BrassInventoryGrid` | [Input](API-Input#brassinventorygrid) | A grid of item slots with drag-and-drop between them. Supports the vanilla gestures (click, right-click half, shift-click, spread drags)… |
| `BrassInventoryLink` | [Input](API-Input#brassinventorylink) | What a group of `BrassInventoryGrid`s share: the stack on the cursor, and any drag in progress. Why this is not on the grid A player… |
| `BrassItem` | [Media](API-Media#brassitem) | An inventory-style slot showing a Minecraft item - the first widget backed by `BrassPlatform`. ```kotlin… |
| `BrassJson` | [Net](API-Net#brassjson) | The one Gson instance the networking module serialises through, and the wire compression helpers. The action bus now rides BSON bytes… |
| `BrassKeybind` | [Input](API-Input#brasskeybind) | Click to capture a key or mouse chord - the control every settings screen needs and the toolkit had none of. ```kotlin val bind =… |
| `BrassKeycap` | [Paint](API-Paint#brasskeycap) | The toolkit's raised keycap chrome, in one place: a flat fill, a 1-px inner border on all four sides, a 1-px outer ring just outside it,… |
| `BrassKeyChord` | [Input](API-Input#brasskeychord) | A key or mouse binding: one main input plus whichever modifiers were held with it. Why this is a value type A binding stored as a bare… |
| `BrassKeyLayer` | [Base](API-Base#brasskeylayer) | A floating layer that gets first refusal on key presses - ahead of keyboard navigation, ahead of Escape, and ahead of the focused text… |
| `BrassLabel` | [Text](API-Text#brasslabel) | A line of text that animates in like every other widget. Elementa's `UIText` is a fine text component but it is not a `BrassWidget`, so… |
| `BrassLayers` | [Surface](API-Surface#brasslayers) | Who sits above whom among a screen's floating layers. Why this exists Z-order was decided in three files that each knew a piece of the… |
| `BrassLayout` | [Layout](API-Layout#brasslayout) | Layout constraints for building reactive, web-like UIs on Elementa. These exist because Elementa's `ChildBasedSizeConstraint` sums its… |
| `BrassLayoutAudit` | [Dev](API-Dev#brasslayoutaudit) |  |
| `BrassLayoutRules` | [Dev](API-Dev#brasslayoutrules) |  |
| `BrassLifecycle` | [Base](API-Base#brasslifecycle) | Teardown for components, which Elementa does not provide. Why this exists Nothing in the toolkit could learn that it had been removed… |
| `BrassListRow` | [Surface](API-Surface#brasslistrow) |  |
| `BrassLoading` | [Surface](API-Surface#brassloading) | An indeterminate loading bar: a brass block that sweeps back and forth inside a recessed track, easing at each end. Deliberately the… |
| `BrassMarkdown` | [Text](API-Text#brassmarkdown) | A read-only markdown text view, built on `BrassVirtualList` so long documents scroll like any other list. Parsing lives in the pure,… |
| `BrassMasterDetail` | [Layout](API-Layout#brassmasterdetail) | A list beside its details that adapts like a phone app: side by side while there is room, and when the `master` would get narrower than… |
| `BrassMessages` | [Net](API-Net#brassmessages) | The message catalog for action failure codes - the translation seam of the networking module. Every built-in code has an English… |
| `BrassMetrics` | [Base](API-Base#brassmetrics) | The handful of numbers that describe how the toolkit's chrome sits in space. Why this exists `EDGE` was declared six times - in… |
| `BrassModal` | [Surface](API-Surface#brassmodal) | A dialog: a titled modal with a bleed-safe body and, optionally, a footer of buttons - the shape every "ask the user one thing" popup… |
| `BrassMotion` | [Base](API-Base#brassmotion) | The one motion for moving between views: switching pages (`BrassPages`, tabs and nav rails) and going into or out of a level… |
| `BrassNativeDraw` | [Platform](API-Platform#brassnativedraw) | A callback that paints with the game's own renderer, for `BrassPlatform.drawNative`. Why handle is untyped The thing being handed over… |
| `BrassNavRail` | [Input](API-Input#brassnavrail) | A vertical list of sections, one selected. The last `pinnedBottom` items sit at the bottom of the rail (Settings, Log out…), the rest… |
| `BrassNavStack` | [Layout](API-Layout#brassnavstack) | Drill-down navigation: a stack of levels where going deeper slides the new level in from the right while the one under it drifts left… |
| `BrassNet` | [Net](API-Net#brassnet) | The unified entry point of the networking module - the only thing UI code talks to directly. One side registers actions by writing… |
| `BrassNetNeoForgeEvents` | [NeoForge](API-NeoForge#brassnetneoforgeevents) |  |
| `BrassNetState` | [Net](API-Net#brassnetstate) | A client-side subscription to a server-pushed value, shared by every caller that asks for the same state id. Updates (including the… |
| `BrassNetTransport` | [Net](API-Net#brassnettransport) | The seam between the unified action API and a specific runtime - the networking analogue of `BrassPlatform`. A NeoForge implementation… |
| `BrassNetValue` | [Net](API-Net#brassnetvalue) | Server-side shared state: a value that broadcasts every change to subscribed clients and answers snapshot requests when a client… |
| `BrassNodeEditor` | [Node](API-Node#brassnodeeditor) | A pannable, zoomable canvas of nodes wired by typed ports; each node is a miniature modal carrying its own fields. The graph… |
| `BrassNodeInspector` | [Node](API-Node#brassnodeinspector) | Optional read-only inspector surface for the currently selected node. Mutation stays in the editor command API so this panel cannot… |
| `BrassNodeMiniMap` | [Node](API-Node#brassnodeminimap) | Optional host-owned minimap. The editor never installs it itself: applications that benefit from a navigator can place it in their own… |
| `BrassNumberInput` | [Input](API-Input#brassnumberinput) | An exact number: a value with a step button at each end, and a middle you can drag to scrub. ```kotlin BrassNumberInput(BrassRange(0f,… |
| `BrassPages` | [Layout](API-Layout#brasspages) | Pages of which one is shown, switched by `tabs` or a `navRail`. With `slide`, a switch the player makes there moves the new page in from… |
| `BrassPageWindow` | [Layout](API-Layout#brasspagewindow) | Which page numbers a pager shows: `1 … 7 8 [9] 10 11 … 40`. Why this is separate from the widget It is the only part of pagination with… |
| `BrassPagination` | [Layout](API-Layout#brasspagination) | Page numbers with prev and next - the companion to any list whose data lives on a server. ```kotlin val pager = BrassPagination(total =… |
| `BrassPaint` | [Paint](API-Paint#brasspaint) | The toolkit's only route to a filled quad. Why this exists Eight components had each grown a private `fill(m, x1, y1, x2, y2, c)` doing… |
| `BrassPanel` | [Surface](API-Surface#brasspanel) | A titled card with a padded, self-contained content area - the shape a screen is built out of. What it does for you, that a bare card… |
| `BrassPermsPayload` | [NeoForge](API-NeoForge#brasspermspayload) | Server -> client: `actionId -> encoded decision` as a BSON map (see AuthDecision.encode). |
| `BrassPermsRequestPayload` | [NeoForge](API-NeoForge#brasspermsrequestpayload) | Client -> server: "send me your permission decisions for every registered action." An `object`, not a class: the codec is… |
| `BrassPlatform` | [Platform](API-Platform#brassplatform) | The seam between `brassui` and Minecraft. The toolkit is deliberately free of Minecraft imports: it draws through Elementa and… |
| `BrassPlatformVisual` | [Media](API-Media#brassplatformvisual) | The base for every widget whose picture comes from the game rather than from the toolkit - `BrassItem`, `BrassEntity`,… |
| `BrassPlayerHead` | [Media](API-Media#brassplayerhead) | A player's avatar - the face from their skin, as every player list in the game shows it. ```kotlin BrassPlayerHead("Notch")             … |
| `BrassPlotHover` | [Surface](API-Surface#brassplothover) | Which slice of a plot the cursor is over. Shared by `BrassChart` and `BrassBarChart` because the fiddly part is identical and easy to… |
| `BrassPopup` | [Surface](API-Surface#brasspopup) | A floating, draggable sub-window with a title bar and a scrolling form body. Shown above the screen via `show`; `dismiss` closes it and… |
| `BrassProgressBar` | [Surface](API-Surface#brassprogressbar) | A determinate progress bar: a recessed track with a brass fill, an optional caption on the left and a percentage on the right. Distinct… |
| `BrassProxy` | [Base](API-Base#brassproxy) | Lets one component stand in for a widget's click target - the label-activates-the-checkbox behaviour every desktop UI has, where the… |
| `BrassQuest` | [Quest](API-Quest#brassquest) | A quest or mission as plain data: objectives with progress, rewards, a status, an optional deadline. `BrassQuestCard` draws it live… |
| `BrassQuestCard` | [Quest](API-Quest#brassquestcard) | A quest or mission drawn from a live `BrassQuest`, in one of three `Style`s: - `Style.FULL` - the quest card: icon, title, giver,… |
| `BrassQuestFormat` | [Quest](API-Quest#brassquestformat) | Text helpers for quests; pure, so tested off-game. |
| `BrassQuestJournal` | [Quest](API-Quest#brassquestjournal) | A whole quest book in one widget, laid out as sidebar \| page \| detail card: |
| `BrassQuestTree` | [Quest](API-Quest#brassquesttree) | A living quest tree in the node editor's idiom: quests are tiles on a grid joined by curved pixel-art wires, in a framed, zoomable viewport. |
| `BrassQuestTreeLayout` | [Quest](API-Quest#brassquesttreelayout) | Grid placement for a quest tree; pure, so tested off-game. A node's column is the length of its longest prerequisite chain (roots in… |
| `BrassRadioGroup` | [Input](API-Input#brassradiogroup) | Exactly one of a set of `BrassCheckbox`es ticked at a time. Why this exists Mutual exclusion was open-coded wherever it was needed -… |
| `BrassRampTheme` | [Core](API-Core#brassramptheme) | A theme built from an ink ramp: give it six greys, a foreground and an edge, and every surface, border and muted-text role is derived… |
| `BrassRange` | [Input](API-Input#brassrange) | A bounded numeric range with an optional step - what `BrassSlider`, `BrassNumberInput` and `BrassRangeSlider` all mean by "a value… |
| `BrassRangeSlider` | [Input](API-Input#brassrangeslider) | A slider with two handles - a filter's "between 20 and 60", a price band, a level range. ```kotlin BrassRangeSlider(BrassRange(0f, 100f,… |
| `BrassRateLimit` | [Net](API-Net#brassratelimit) | A per-player, per-action request budget: at most `max` actions inside any rolling `perSeconds` window. Enforced server-side in… |
| `BrassRect` | [Layout](API-Layout#brassrect) | An axis-aligned rectangle. Replaces the `FloatArray(4)` that `BrassCull`, `BrassTooltip` and `BrassTable` passed around. Two problems… |
| `BrassRelativeTime` | [Text](API-Text#brassrelativetime) | "How long ago", in words - the arithmetic behind `BrassTimeAgo`. Why it is not on the widget Same reason `BrassPageWindow` is not on… |
| `BrassReplyPayload` | [NeoForge](API-NeoForge#brassreplypayload) | Server -> client: the result of one action request, addressed by `requestId`. |
| `BrassResize` | [Layout](API-Layout#brassresize) | Makes a frame resizable by dragging its edges and corners, as eight invisible grips laid over the border band. Used by both… |
| `BrassRowLayout` | [Layout](API-Layout#brassrowlayout) |  |
| `BrassRowScope` | [Core](API-Core#brassrowscope) | The horizontal counterpart to `BrassColumnScope`. |
| `BrassScreen` | [Core](API-Core#brassscreen) | Base Elementa screen with a full-bleed `backdropColor` already laid into the window; subclasses add their content to `background`. A… |
| `BrassScrollArea` | [Layout](API-Layout#brassscrollarea) | A scroll view with its scrollbar and content inset already wired up - the four-line dance every scrolling list otherwise repeats by… |
| `BrassScrollbar` | [Layout](API-Layout#brassscrollbar) | A scrollbar in the toolkit's grammar: a thin recessed track with a flat grip that brightens toward brass on hover or while dragged.… |
| `BrassScrollbarModel` | [Layout](API-Layout#brassscrollbarmodel) | The arithmetic behind a scrollbar: where the grip sits, how far it travels, and what an offset a drag or a track click implies. Why this… |
| `BrassScrollMemory` | [Layout](API-Layout#brassscrollmemory) | Where the scroll views under a component are scrolled to, so a subtree that has to be rebuilt (new data with a different shape) comes… |
| `BrassScrollSelector` | [Input](API-Input#brassscrollselector) | A horizontal option carousel. The selected option sits centred and bright; neighbours fade at the edges. Click the right half to… |
| `BrassSearchField` | [Input](API-Input#brasssearchfield) | A text field for filtering: a search glyph, a clear button that appears once there is something to clear, and a debounce so the filter… |
| `BrassSectionHeader` | [Layout](API-Layout#brasssectionheader) |  |
| `BrassSidebar` | [Layout](API-Layout#brasssidebar) | A sidebar for a screen with many sections: group captions and rows that say what matters at a glance - an icon, a name, a live count on… |
| `BrassSkeleton` | [Media](API-Media#brassskeleton) | A loading placeholder: a recessed block with a soft highlight sweeping across it. Why this exists The sweep was written for `BrassImage`… |
| `BrassSkins` | [Net](API-Net#brassskins) |  |
| `BrassSlider` | [Input](API-Input#brassslider) | A slider built from the toolkit's filled-card shape (see `BrassCard.filledTrack`) - the same recessed card the progress bar uses, filled… |
| `BrassSmallCaps` | [Text](API-Text#brasssmallcaps) | The small glyph sheets `BrassTag` draws its text from - one cell per character, with a JSON atlas beside each sheet giving the cell size… |
| `BrassSpacing` | [Layout](API-Layout#brassspacing) | The toolkit's spacing scale - the handful of paddings and gaps every card and screen is built from. Why this exists There was no shared… |
| `BrassSplitPane` | [Layout](API-Layout#brasssplitpane) | Two panes with a divider you can drag - a tree beside its details, a list beside a preview, an editor beside its output. ```kotlin //… |
| `BrassSquareButton` | [Input](API-Input#brasssquarebutton) | A small keycap that shows a single centred pixel `icon` (a `BrassIcons.Icon`). Used for toolbar / window-control buttons (close,… |
| `BrassStat` | [Surface](API-Surface#brassstat) |  |
| `BrassState` | [Base](API-Base#brassstate) | A value widgets can watch. Assign to `value` and everything bound to it updates. The alternative it replaces is driving the UI from a… |
| `BrassStatePayload` | [NeoForge](API-NeoForge#brassstatepayload) | Server -> client: a state value changed; subscribers for `stateId` update. |
| `BrassStats` | [Base](API-Base#brassstats) | Frame instrumentation for the dev overlay: frame rate, frame time, how many widgets were painted versus culled, and how much drawing… |
| `BrassSubscribePayload` | [NeoForge](API-NeoForge#brasssubscribepayload) | Client -> server: "I am now watching `stateId` - send me its current value." |
| `BrassSwatch` | [Paint](API-Paint#brassswatch) | A raised colour chip, the same keycap the accent swatches in the appearance card wear - a flat fill of the colour, a lighter top-lit… |
| `BrassSyntax` | [Text](API-Text#brasssyntax) | Syntax highlighting for fenced code blocks, driven by `assets/brassui/syntax_rules.json` - 214 languages under 396 aliases, each a… |
| `BrassTable` | [Surface](API-Surface#brasstable) | A scrollable, selectable table of `T` - player lists, log views, file browsers, anything row-shaped. ```kotlin val table =… |
| `BrassTabSwitch` | [Input](API-Input#brasstabswitch) | A segmented row of keycap tabs, exactly one selected. The active tab animates to the brass accent, the rest sit neutral; clicking a tab… |
| `BrassTag` | [Text](API-Text#brasstag) | A tag / chip: a short run of text in a flat outlined rectangle - the top edge of a `BrassCard` and nothing else. No rounded corners, no… |
| `BrassTagStyle` | [Text](API-Text#brasstagstyle) | What a `BrassTag` *means*, rather than what colour it is. Why this exists The tag palette was 22 `Color` constants on `BrassTag`'s… |
| `BrassText` | [Core](API-Core#brasstext) | Text primitives for the toolkit. Every one returns a `BrassLabel` / `BrassWrappedLabel` - real `BrassWidget`s drawn through `BrassFont`,… |
| `BrassTextArea` | [Text](API-Text#brasstextarea) | A multi-line text field: word-wrapped, scrollable, selectable, with a caret you can move by clicking, dragging or with the arrow keys.… |
| `BrassTextEdit` | [Text](API-Text#brasstextedit) | The caret, the selection, and every edit that acts on them — shared by the single-line `BrassTextInput` and the multi-line… |
| `BrassTextField` | [Text](API-Text#brasstextfield) | Anything that is a text field for the purposes of "is the user typing right now". Why this exists `BrassScreen` has to know whether a… |
| `BrassTextInput` | [Text](API-Text#brasstextinput) | A text field with the editing behaviour people expect from a real one: click or drag to select, double-click to select a word,… |
| `BrassTheme` | [Core](API-Core#brasstheme) | A complete palette for the toolkit. Assign one to `Colors.theme` and every widget follows it. Writing a theme Everything is an `open`… |
| `BrassThemeCard` | [Settings](API-Settings#brassthemecard) | The appearance card: a theme picker and an accent picker, wired straight to `BrassThemes`. A port of the BrassWorks launcher's… |
| `BrassThemes` | [Core](API-Core#brassthemes) | The global theme registry: the list of themes an app can offer, which one is live, and the accent tint layered on top of it. The static… |
| `BrassTimeAgo` | [Text](API-Text#brasstimeago) | A timestamp that reads as "how long ago" and keeps itself current - `just now`, `4m ago`, `3d ago`. ```kotlin BrassTimeAgo(lastSeen)    … |
| `BrassToast` | [Surface](API-Surface#brasstoast) | A notification toast - a keycap chip that slides in from the right edge, holds, then slides back out. The accent and glyph come from the… |
| `BrassToggle` | [Input](API-Input#brasstoggle) | A toggle built from the same filled-card shape as the slider and progress bar (see `BrassCard.filledTrack`): a recessed card that fills… |
| `BrassTooltip` | [Surface](API-Surface#brasstooltip) | Hover tooltips, drawn as a card above everything else. Attach one to any component: ```kotlin BrassTooltip.attach(button, "Start the… |
| `BrassTree` | [Base](API-Base#brasstree) | Walking the component tree, once. Why this exists Eight places in the toolkit had each written the same ancestor loop - "climb `parent`… |
| `BrassTreeGuides` | [Layout](API-Layout#brasstreeguides) | The anatomy of a tree row: how far it indents, where its expand glyph sits, and the hairlines that connect it to its ancestors. Why this… |
| `BrassTreeView` | [Surface](API-Surface#brasstreeview) | A tree of `T` - a file browser, a config hierarchy, a nested data structure. ```kotlin val tree = BrassTreeView<File>(     roots =… |
| `BrassUiSession` | [Base](API-Base#brassuisession) | Put the toolkit's global state back to how it starts. Why this exists A handful of the toolkit's pieces are `object`s holding mutable… |
| `BrassValue` | [Base](API-Base#brassvalue) | One contract for every control that holds a value. Why this exists The twelve stateful widgets had twelve different answers to "read it,… |
| `brassValue` | [Net](API-Net#brassvalue) |  (in BrassNetValue.kt) |
| `BrassValueHolder` | [Base](API-Base#brassvalueholder) | The state and plumbing behind `BrassValue`, for a widget to compose. Kotlin interfaces cannot hold state, and the alternative -… |
| `BrassVBox` | [Layout](API-Layout#brassvbox) | A vertical stack: children are appended top to bottom with an even `gap`, and the box sizes itself to whatever it ends up holding. This… |
| `BrassVirtualList` | [Layout](API-Layout#brassvirtuallist) | A scrolling list that creates no component per row - rows are painted directly and only the ones in the viewport are touched. Subclasses… |
| `BrassVirtualSlotList` | [Input](API-Input#brassvirtualslotlist) | A virtualized, scrollable one-column list of item slots - a catalogue or search-result list where the rows are real `BrassInventoryGrid`… |
| `BrassWidget` | [Base](API-Base#brasswidget) | The base every Brass* widget extends, and the source of the toolkit's look and feel: - Raised "keycap" render: a flat fill, a 1-px inner… |
| `BrassWindow` | [Surface](API-Surface#brasswindow) | The window chrome: a flat panel (fill + inner border + near-black outer ring) with a title bar - title, subtitle, and three working… |
| `BrassWire` | [Paint](API-Paint#brasswire) | The toolkit's connection wire - the node editor's wires, usable anywhere (the quest tree draws the same ones). Drawn in world units… |
| `BrassworksProfile` | [Net](API-Net#brassworksprofile) | Resolves a player's profile from the BrassWorks player API — one request per key for the life of the process, on a small pool of daemon… |
| `BrassWrappedLabel` | [Text](API-Text#brasswrappedlabel) | The wrapping counterpart to `BrassLabel` - body text that word-wraps to the width it is given and grows taller as it wraps, drawn… |
| `ButtonField` | [Node](API-Node#buttonfield) | A momentary action button inside a node - runs `onClick` on press. Stateless, so it serializes to nothing meaningful; it exists for a… |
| `ColorField` | [Node](API-Node#colorfield) | A colour-display field: the colour shown as the same raised keycap swatch the appearance card's accent chips wear (see `BrassSwatch`),… |
| `Colors` | [Core](API-Core#colors) | How every brassui component reads colour. Each name is a role - "the fill of an interactive control", not "dark grey #1B1B1B" - and each… |
| `column` | [Core](API-Core#column) |  (in BrassDsl.kt) |
| `CommandStack` | [Node](API-Node#commandstack) | The undo/redo history for a `graph`. Commands are pushed already-applied; `undo` reverts the newest and parks it for `redo`, and any… |
| `ConnectionRule` | [Node](API-Node#connectionrule) |  |
| `decodeAuthDecision` | [Net](API-Net#decodeauthdecision) |  (in BrassAuth.kt) |
| `DefaultNodes` | [Node](API-Node#defaultnodes) | A ready-made palette of node types - the ones the demo shows and a sensible starting set for an app. Kept as its own GL-free object (no… |
| `DevTree` | [Dev](API-Dev#devtree) | The scrolling UI tree. Rebuilt about once a second (so a newly opened popup shows up) and immediately whenever a node is expanded or… |
| `disposeWith` | [Base](API-Base#disposewith) |  (in BrassLifecycle.kt) |
| `EditorView` | [Node](API-Node#editorview) | A snapshot of the editor camera: the world → widget-pixel pan and the zoom (1f = 100%). Hosts use `BrassNodeEditor.view` to capture the… |
| `encode` | [Net](API-Net#encode) | Wire forms of a decision, for the permission-sync payload: "grant", or "deny:<reason>". The reason survives the round trip so the client… |
| `EnumField` | [Node](API-Node#enumfield) | A cycler over `options`, drawn as a mini keycap with prev/next arrows. `options` are the stored values (saved to JSON, read by… |
| `err` | [Net](API-Net#err) |  (in BrassActionResult.kt) |
| `ExecutionReport` | [Node](API-Node#executionreport) |  |
| `ExecutionState` | [Node](API-Node#executionstate) |  |
| `ExecutionUpdate` | [Node](API-Node#executionupdate) |  |
| `Field` | [Core](API-Core#field) | A form field: a small muted caption stacked above its `control` - the launcher's `Field`. The control is any component; it's re-parented… |
| `FrameTone` | [Node](API-Node#frametone) |  |
| `GraphBookmark` | [Node](API-Node#graphbookmark) |  |
| `GraphChange` | [Node](API-Node#graphchange) |  |
| `GraphCommand` | [Node](API-Node#graphcommand) | One undoable edit to a `NodeGraph`. A command is created *already applied* (the editor performs the edit live and hands the finished… |
| `GraphComment` | [Node](API-Node#graphcomment) |  |
| `GraphFrame` | [Node](API-Node#graphframe) |  |
| `GraphNode` | [Node](API-Node#graphnode) | A live node in a graph: its type, canvas position, collapse state, and the field instances holding its values. Everything animatable is… |
| `GraphScheduler` | [Node](API-Node#graphscheduler) | Deterministic graph scheduler with data flow, event-flow gating, asynchronous node support and a small debugger. Nodes are topologically… |
| `grid` | [Core](API-Core#grid) |  (in BrassDsl.kt) |
| `InMemoryNodeCollaborationHub` | [Node](API-Node#inmemorynodecollaborationhub) | In-process transport useful for tests, split-screen editors and local preview tools. |
| `LauncherBrowserDemo` | [NeoForge](API-NeoForge#launcherbrowserdemo) | A static mock of the BrassWorks launcher's "Add content" browser, rebuilt in `brassui`. Its only job is to put the toolkit under a real… |
| `Link` | [Node](API-Node#link) | A wire between an output and an input, with a connect flash and an eased selection outline. |
| `LinkRejection` | [Node](API-Node#linkrejection) |  |
| `LinkValidation` | [Node](API-Node#linkvalidation) |  |
| `Markdown` | [Text](API-Text#markdown) | The pure, Minecraft/Elementa-free markdown parser behind `BrassMarkdown` - a small visual subset: `#`/`##`/`###` headings, `- ` bullets,… |
| `MoveCommentsCommand` | [Node](API-Node#movecommentscommand) | Move a set of notes (comments) by stable id - the note twin of `MoveNodesCommand`, so a group drag that includes notes stays a… |
| `MoveNodesCommand` | [Node](API-Node#movenodescommand) | Move a set of nodes, by stable id, from an old to a new position. The fine-grained case: it touches only the moved nodes' coordinates,… |
| `NeoForgeAuthorizer` | [NeoForge](API-NeoForge#neoforgeauthorizer) | The server-side authorizer. When a custom permission handler is active (a permission mod, say), the action's declared permission node is… |
| `NeoForgeBrassNet` | [NeoForge](API-NeoForge#neoforgebrassnet) | The NeoForge end of the networking seam: registers the payloads, discovers action sets from FML scan data, adapts the game's threads to… |
| `NeoForgeBrassNetTransport` | [NeoForge](API-NeoForge#neoforgebrassnettransport) | The NeoForge `BrassNetTransport`: the game connection as the wire, the game thread as the UI thread. |
| `NeoForgeDemoCapture` | [NeoForge](API-NeoForge#neoforgedemocapture) | The game-side half of `BrassDemoCapture`: read a rectangle back off the frame, and encode PNGs/GIFs. Why it reads the screen rather than… |
| `NeoForgeDemoHost` | [NeoForge](API-NeoForge#neoforgedemohost) | The gallery as the in-game `/brassui` screen. This is the whole of what the gallery needs from Minecraft. Everything else in that screen… |
| `NeoForgeNetClientEvents` | [NeoForge](API-NeoForge#neoforgenetclientevents) |  |
| `NeoForgeNetCommands` | [NeoForge](API-NeoForge#neoforgenetcommands) | The `/brassui action <id> <json>` test bridge: send any registered action from chat without a UI, and print its translated outcome.… |
| `NeoForgeNetDiscovery` | [NeoForge](API-NeoForge#neoforgenetdiscovery) | Finds every `@BrassActionSet` object in every loaded mod - including this one - using the same scan data FML already builds for `@Mod`… |
| `NeoForgeNetServerEvents` | [NeoForge](API-NeoForge#neoforgenetserverevents) |  |
| `NeoForgePlatform` | [NeoForge](API-NeoForge#neoforgeplatform) | The NeoForge implementation of `BrassPlatform` — everything `brassui` needs from Minecraft, kept on this side of the seam so the toolkit… |
| `NeoForgePlatformSetup` | [NeoForge](API-NeoForge#neoforgeplatformsetup) |  |
| `NeoForgeStateSubscriptions` | [NeoForge](API-NeoForge#neoforgestatesubscriptions) | Client-side state subscriptions, keyed by state id. `NeoForgeBrassNet.onState` delivers into this on the render thread, so widget… |
| `NodeAccessibilityEntry` | [Node](API-Node#nodeaccessibilityentry) |  |
| `NodeAutoLayout` | [Node](API-Node#nodeautolayout) | Pure, deterministic auto-layout for a node graph. Connected components are arranged as column flows reading left to right - the way a… |
| `NodeCollaborationSession` | [Node](API-Node#nodecollaborationsession) | A Lamport-clock last-writer-wins session. Concurrent edits use actor ID as a stable tie-breaker, so every peer converges on the same… |
| `NodeCollaborationTransport` | [Node](API-Node#nodecollaborationtransport) | Transport boundary for collaboration. WebSocket, IPC and game-network adapters only need publish and subscribe; ordering, echo… |
| `NodeCollaborativeDocument` | [Node](API-Node#nodecollaborativedocument) |  |
| `NodeCollaborativeEdit` | [Node](API-Node#nodecollaborativeedit) |  |
| `NodeDiagnostic` | [Node](API-Node#nodediagnostic) |  |
| `NodeDiagnosticSeverity` | [Node](API-Node#nodediagnosticseverity) |  |
| `NodeDrawCtx` | [Node](API-Node#nodedrawctx) | The context a node control is drawn into: the zoomed canvas matrix, the host, and the mouse. |
| `NodeEditorAction` | [Node](API-Node#nodeeditoraction) |  |
| `NodeEditorPlugin` | [Node](API-Node#nodeeditorplugin) |  |
| `NodeExecutionContext` | [Node](API-Node#nodeexecutioncontext) |  |
| `NodeExecutor` | [Node](API-Node#nodeexecutor) |  |
| `NodeField` | [Node](API-Node#nodefield) | A node's inline setting: draws its own control with the toolkit's shared painters, handles its own press/scrub, and encodes to a… |
| `NodeGlyph` | [Node](API-Node#nodeglyph) | Tiny pixel glyphs the node editor stamps in world units - a triangular arrow and a collapse chevron. Drawn as stepped 1-px rows so they… |
| `NodeGraph` | [Node](API-Node#nodegraph) | The pure-data graph: nodes and links, plus the mutation ops an editor drives. Holding the graph as plain data (rather than as a tree of… |
| `NodeGraphDiagnostics` | [Node](API-Node#nodegraphdiagnostics) | Fast, side-effect-free validation intended for editor feedback and CI. Execution remains the final authority, but these diagnostics… |
| `NodeGraphExport` | [Node](API-Node#nodegraphexport) | Portable vector export for docs, issue reports and collaboration previews. It intentionally exports graph content rather than the editor… |
| `NodeGraphInspector` | [Node](API-Node#nodegraphinspector) |  |
| `NodeGraphNavigator` | [Node](API-Node#nodegraphnavigator) |  |
| `NodeHitTester` | [Node](API-Node#nodehittester) | Shared world-space hit testing. The canvas controller delegates here, and plugin-owned overlays can use the same geometry instead of… |
| `NodeImportResult` | [Node](API-Node#nodeimportresult) |  |
| `NodeInputs` | [Node](API-Node#nodeinputs) | Values presented to one node invocation. Multiple values are retained for multi-connect inputs; `first` is the convenient single-input path. |
| `NodeInspectorSnapshot` | [Node](API-Node#nodeinspectorsnapshot) |  |
| `NodeIO` | [Node](API-Node#nodeio) | The native save/load formats for a `NodeGraph`: a versioned BSON document for the wire and the editor's fast save path (numbers stay… |
| `NodeLayout` | [Node](API-Node#nodelayout) | Where every piece of a node sits, in world units, shared by the drawing and the hit-testing so a click always lands exactly on the pixel… |
| `NodeNavigatorItem` | [Node](API-Node#nodenavigatoritem) |  |
| `NodeNavigatorSnapshot` | [Node](API-Node#nodenavigatorsnapshot) |  |
| `NodePluginApi` | [Node](API-Node#nodepluginapi) | The stable plugin surface. It deliberately exposes registrations rather than editor internals, so plugins can add types, connection… |
| `NodeRegistry` | [Node](API-Node#noderegistry) | The set of node types an editor can build. Register the ones your app offers (including custom types with custom `NodeField`s); the… |
| `NodeRenderer` | [Node](API-Node#noderenderer) |  |
| `NodeResult` | [Node](API-Node#noderesult) |  |
| `NodeRunState` | [Node](API-Node#noderunstate) |  |
| `NodeSelectionController` | [Node](API-Node#nodeselectioncontroller) | Selection is model state, not input state. Keeping these operations outside the editor means a host inspector, command palette or… |
| `NodeTemplate` | [Node](API-Node#nodetemplate) |  |
| `NodeTrace` | [Node](API-Node#nodetrace) |  |
| `NodeType` | [Node](API-Node#nodetype) | A node type: its title, accent, ports and a factory for a fresh set of `NodeField`s. Registered in a `NodeRegistry`, it drives both the… |
| `NodeView` | [Node](API-Node#nodeview) | Draws one node as a miniature modal: the toolkit's floating card body with a stacked window header (a per-node accent seam), a collapse… |
| `NodeWire` | [Node](API-Node#nodewire) | The node editor's wires: `BrassWire` (the shared pixel-art curve, see there) plus the editor-only extras - the direction arrow and the… |
| `NodeWorkflowService` | [Node](API-Node#nodeworkflowservice) | User workflow memory and reusable subgraphs. It is deliberately independent of rendering and input: a host can seed favorites/templates… |
| `ok` | [Net](API-Net#ok) |  (in BrassActionResult.kt) |
| `openQuickTextEntry` | [Node](API-Node#openquicktextentry) | A floating focused text input that commits on Enter. Any dismissal that was not a successful Enter commits too, so a typed value is… |
| `payloadAs` | [Net](API-Net#payloadas) |  (in BrassActionResult.kt) |
| `Pixels` | [Core](API-Core#pixels) |  (in BrassDsl.kt) |
| `Port` | [Node](API-Node#port) | One socket on a node's edge. `maxConnections` is enforced independently on both ends. A single input keeps Blueprint's useful… |
| `PortRef` | [Node](API-Node#portref) |  |
| `PortShape` | [Node](API-Node#portshape) |  |
| `PortType` | [Node](API-Node#porttype) | Visual and behavioural metadata shared by every port of a connection type. Compatibility is deliberately a predicate rather than an… |
| `proxiedBy` | [Base](API-Base#proxiedby) |  (in BrassProxy.kt) |
| `ReroutePoint` | [Node](API-Node#reroutepoint) |  |
| `Row` | [Core](API-Core#row) | A labelled value line: a muted `label` on the left and a `value` on the right. The container is split 50/50 with a strict grid (no… |
| `row` | [Core](API-Core#row) |  (in BrassDsl.kt) |
| `SliderField` | [Node](API-Node#sliderfield) | A 0..1 scrubber, drawn as a filled track + grip with a value readout. |
| `SnapshotCommand` | [Node](API-Node#snapshotcommand) | The coarse fallback: the whole graph serialized `before` and `after` an edit. Reloading is O(graph), so this is for structural edits… |
| `StepperField` | [Node](API-Node#stepperfield) | A stepped integer in `min`..`max`, drawn as a mini keycap with -/+ ends. |
| `target` | [Dev](API-Dev#target) |  (in TreeRow.kt) |
| `ToggleField` | [Node](API-Node#togglefield) | An on/off switch, drawn as a miniature toggle track + grip. |
| `Vec2Field` | [Node](API-Node#vec2field) | A 2-component vector value (x, y), drawn as two mini keycaps you scrub left/right - the standard inline control for a position or an… |
| `WireStyle` | [Node](API-Node#wirestyle) | A wire's colour-coded socket kind. A wire is only allowed between an output and an input of the same type; the colour is read from the… |
