<html>
<body>
<!--StartFragment--><html><head></head><body><h1>VirtualShulker Wiki</h1>
<p>Welcome to the official documentation for the VirtualShulker plugin. Here you'll find setup instructions, usage guides, command references, and customization tips for VirtualShulker.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#getting-started">Getting Started</a></li>
<li><a href="https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#how-it-works">How It Works</a></li>
<li><a href="https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#commands">Commands</a></li>
<li><a href="https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#permissions">Permissions</a></li>
<li><a href="https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#configuration">Configuration</a></li>
<li><a href="https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#anti-duplication-system">Anti-Duplication System</a></li>
<li><a href="https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#advanced-features">Advanced Features</a></li>
<li><a href="https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#faq">FAQ</a></li>
<li><a href="https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#contributing">Contributing</a></li>
<li><a href="https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#support">Support</a></li>
</ul>
<hr>
<h2>Getting Started</h2>
<p>VirtualShulker allows Minecraft players to access shulker box inventories directly from their inventory without needing to place them in the world. The plugin features a cutting-edge anti-duplication system with multiple security layers.</p>
<h3>System Requirements</h3>
<ul>
<li><strong>Minecraft Version:</strong> 1.21.8+</li>
<li><strong>Server Software:</strong> Paper/Purpur (recommended) or Spigot</li>
<li><strong>Java Version:</strong> 21+</li>
</ul>
<h3>Installation</h3>
<ol>
<li>Download the latest release from <a href="https://github.com/MathsAnalysis/VirtualShulker/releases">GitHub Releases</a></li>
<li>Place the <code>vshulker.jar</code> file in your server's <code>plugins</code> folder</li>
<li>Restart your Minecraft server</li>
<li>The plugin will automatically create a <code>VirtualShulker</code> folder with <code>config.yml</code></li>
<li>(Optional) Customize the configuration and reload with <code>/vs reload</code></li>
</ol>
<h3>First Use</h3>
<ol>
<li>Get a shulker box (any color)</li>
<li>Hold it in your main hand or off hand</li>
<li><strong>Shift + Right Click</strong> to open the virtual inventory</li>
<li>Modify contents as needed</li>
<li>Close the inventory (ESC) to save changes</li>
</ol>
<hr>
<h2>How It Works</h2>
<h3>Opening Virtual Shulker Boxes</h3>
<p><strong>Method:</strong> Hold a shulker box and press <strong>Shift + Right Click</strong></p>
<p>The plugin will:</p>
<ul>
<li>Validate the shulker box and its contents (NBT validation)</li>
<li>Create a snapshot of your inventory state</li>
<li>Open a virtual inventory with the shulker's contents</li>
<li>Start continuous session validation (every tick)</li>
</ul>
<h3>Automatic Closing</h3>
<p>The virtual shulker will automatically close when:</p>
<ul>
<li>You take damage</li>
<li>You teleport or change worlds</li>
<li>You disconnect from the server</li>
<li>You die</li>
<li>The system detects manipulation attempts</li>
</ul>
<h3>Content Saving</h3>
<p><strong>Auto-save triggers:</strong></p>
<ul>
<li>Every inventory modification (2-tick delay for batching)</li>
<li>When closing the inventory</li>
<li>During session validation checks</li>
</ul>
<p><strong>Security checks before saving:</strong></p>
<ul>
<li>Transaction pattern analysis</li>
<li>Inventory snapshot comparison</li>
<li>NBT validation</li>
<li>Impossible modification detection</li>
</ul>
<blockquote>
<p>⚠️ <strong>Important:</strong> If the anti-duplication system detects suspicious activity, changes will NOT be saved and you'll receive a notification.</p>
</blockquote>
<hr>
<h2>Commands</h2>
<p>All commands support the <code>/vs</code> alias as a shortcut for <code>/virtualshulker</code>.</p>
<h3>Available Commands</h3>

Command | Permission Required | Description
-- | -- | --
/vs help | virtualshulker.command.help | Display all available commands
/vs reload | virtualshulker.command.reload | Reload plugin configuration
/vs debug [player] | virtualshulker.command.debug | Show debug information for a player
/vs cleanup [player] | virtualshulker.command.cleanup | Force cleanup player session state
/vs stats | virtualshulker.command.stats | Display system statistics


<p><strong>Examples:</strong></p>
<pre><code class="language-bash"># Give admin group full access
/lp group admin permission set virtualshulker.* true

# Give moderator group all commands but not use
/lp group moderator permission set virtualshulker.command.* true

# Give specific player full access
/lp user Steve permission set virtualshulker.* true
</code></pre>
<hr>
<h3>Quick Reference Commands</h3>
<p><strong>Grant to Groups:</strong></p>
<pre><code class="language-bash"># Everyone can use virtual shulkers
/lp group default permission set virtualshulker.use true

# Admins get full access
/lp group admin permission set virtualshulker.* true

# Moderators get all commands
/lp group moderator permission set virtualshulker.command.* true
</code></pre>
<p><strong>Grant to Players:</strong></p>
<pre><code class="language-bash"># Give player ability to use virtual shulkers
/lp user PlayerName permission set virtualshulker.use true

# Give player full access
/lp user PlayerName permission set virtualshulker.* true

# Give player specific command
/lp user PlayerName permission set virtualshulker.command.debug true
</code></pre>
<p><strong>Remove Permissions:</strong></p>
<pre><code class="language-bash"># Remove from player
/lp user PlayerName permission unset virtualshulker.use

# Remove from group
/lp group default permission unset virtualshulker.use
</code></pre>
<hr>
<h3>Permission Troubleshooting</h3>
<p><strong>Problem:</strong> Player can't open virtual shulkers</p>
<p><strong>Solutions:</strong></p>
<ol>
<li>Check <code>config.yml</code> - if <code>use: "virtualshulker.use"</code>, player needs the permission</li>
<li>Grant permission: <code>/lp user PlayerName permission set virtualshulker.use true</code></li>
<li>Or set <code>use: ""</code> in config to allow everyone</li>
</ol>
<p><strong>Problem:</strong> Admin can't use commands</p>
<p><strong>Solutions:</strong></p>
<ol>
<li>Make sure they're OP: <code>/op PlayerName</code></li>
<li>Or grant specific permission: <code>/lp user PlayerName permission set virtualshulker.command.reload true</code></li>
<li>Or grant all: <code>/lp user PlayerName permission set virtualshulker.* true</code></li>
</ol>
<p><strong>Problem:</strong> Commands work but can't open shulkers</p>
<p><strong>Solution:</strong> The <code>use</code> permission is separate from command permissions. Grant <code>virtualshulker.use</code>.</p>
<hr>
<h3>Backwards Compatibility</h3>
<p>The legacy <code>virtualshulker.admin</code> permission from older versions is still supported but deprecated.</p>
<p><strong>Old way (still works):</strong></p>
<pre><code class="language-bash">/lp group admin permission set virtualshulker.admin true
</code></pre>
<p><strong>New way (recommended):</strong></p>
<pre><code class="language-bash">/lp group admin permission set virtualshulker.* true
# or for specific commands:
/lp group admin permission set virtualshulker.command.* true
</code></pre>
<blockquote>
<p>ℹ️ <strong>Note:</strong> The new permission system provides better control. We recommend migrating to the new permissions for more flexibility.</p>
</blockquote>
<hr>
<h2>Configuration</h2>
<p>The configuration file is located at <code>plugins/VirtualShulker/config.yml</code>.</p>
<h3>Complete Configuration File</h3>
<pre><code class="language-yaml"># VirtualShulker Configuration

shulker:
  # Inventory size (must be multiple of 9: 9, 18, 27, 36, 45, 54)
  size: 27
  
  # Inventory title (supports MiniMessage format)
  title: "&lt;gold&gt;&lt;bold&gt;Virtual Shulker"

# Messages (support MiniMessage and legacy color codes)
messages:
  opened: "&lt;green&gt;Shulker opened!"
  closed: "&lt;red&gt;Shulker closed!"
  closed-damage: "&lt;red&gt;Shulker automatically closed due to damage!"
  no-permission: "&lt;red&gt;You don't have permission to use this command!"
  reload: "&lt;green&gt;Plugin reloaded successfully!"

# Permissions
permissions:
  # Permission to use virtual shulkers (shift + right-click)
  # Options:
  #   ""  or "*"                 = Everyone can use (no permission required)
  #   "virtualshulker.use"       = Requires specific permission
  use: ""
  
  # Permission for admin commands (always required)
  admin: "virtualshulker.admin"
</code></pre>
<h3>Configuration Options Explained</h3>
<h4><code>shulker.size</code></h4>
<p>The number of slots in the virtual inventory.</p>
<ul>
<li><strong>Valid values:</strong> 9, 18, 27, 36, 45, 54 (multiples of 9)</li>
<li><strong>Default:</strong> 27 (same as standard shulker box)</li>
<li><strong>Note:</strong> This only affects the GUI size, not the actual storage capacity</li>
</ul>
<h4><code>shulker.title</code></h4>
<p>The title displayed at the top of the virtual inventory.</p>
<ul>
<li><strong>Format:</strong> MiniMessage or legacy color codes</li>
<li><strong>Default:</strong> <code>&lt;gold&gt;&lt;bold&gt;Virtual Shulker</code></li>
<li><strong>Examples:</strong>
<pre><code class="language-yaml">title: "&lt;gradient:red:blue&gt;Rainbow Shulker"title: "&lt;green&gt;✦ Storage Box ✦"title: "§6§lShulker Box"
</code></pre></li>
</ul>
<h4><code>messages.*</code></h4>
<p>Customizable messages shown to players.</p>
<ul>
<li><strong>Format:</strong> MiniMessage (<code>&lt;color&gt;</code>) or legacy codes (<code>§</code>, <code>&amp;</code>)</li>
<li><strong>Default:</strong> Italian messages (can be changed to any language)</li>
</ul>
<h4><code>permissions.use</code></h4>
<p>Controls who can open virtual shulkers.</p>
<ul>
<li><code>""</code> or <code>"*"</code> = No permission required (everyone)</li>
<li><code>"virtualshulker.use"</code> = Requires specific permission</li>
</ul>
<h4><code>permissions.admin</code></h4>
<p>Controls access to admin commands.</p>
<ul>
<li><strong>Always required</strong> regardless of use permission</li>
<li><strong>Default:</strong> <code>virtualshulker.admin</code></li>
</ul>
<h3>MiniMessage Formatting Guide</h3>
<p>The plugin uses <a href="https://docs.advntr.dev/minimessage/format.html">MiniMessage</a> for text formatting:</p>
<p><strong>Colors:</strong></p>
<pre><code class="language-yaml">"&lt;black&gt;Black"
"&lt;dark_blue&gt;Dark Blue"
"&lt;dark_green&gt;Dark Green"
"&lt;dark_aqua&gt;Dark Aqua"
"&lt;dark_red&gt;Dark Red"
"&lt;dark_purple&gt;Dark Purple"
"&lt;gold&gt;Gold"
"&lt;gray&gt;Gray"
"&lt;dark_gray&gt;Dark Gray"
"&lt;blue&gt;Blue"
"&lt;green&gt;Green"
"&lt;aqua&gt;Aqua"
"&lt;red&gt;Red"
"&lt;light_purple&gt;Light Purple"
"&lt;yellow&gt;Yellow"
"&lt;white&gt;White"
</code></pre>
<p><strong>Formatting:</strong></p>
<pre><code class="language-yaml">"&lt;bold&gt;Bold Text"
"&lt;italic&gt;Italic Text"
"&lt;underline&gt;Underlined Text"
"&lt;strikethrough&gt;Strikethrough"
"&lt;obfuscated&gt;Obfuscated"
</code></pre>
<p><strong>Combined:</strong></p>
<pre><code class="language-yaml">"&lt;gold&gt;&lt;bold&gt;Golden Bold"
"&lt;red&gt;&lt;italic&gt;Red Italic"
"&lt;gradient:red:blue&gt;Rainbow Gradient"
"&lt;rainbow&gt;Rainbow Text"
</code></pre>
<h3>Legacy Color Codes</h3>
<p>Also supports legacy <code>§</code> and <code>&amp;</code> color codes:</p>
<pre><code class="language-yaml">"§6§lGolden Bold"
"&amp;c&amp;oRed Italic"
</code></pre>
<hr>
<h2>Anti-Duplication System</h2>
<p>VirtualShulker features one of the most advanced anti-duplication systems available for Minecraft plugins, with <strong>6 independent security layers</strong>.</p>
<h3>Security Architecture</h3>
<pre><code>┌─────────────────────────────────────┐
│   Layer 1: Transaction Tracking    │ ← Records every action
├─────────────────────────────────────┤
│   Layer 2: NBT Validation          │ ← Validates item data
├─────────────────────────────────────┤
│   Layer 3: Inventory Snapshot      │ ← SHA-256 hashing
├─────────────────────────────────────┤
│   Layer 4: Continuous Validation   │ ← Every tick (20Hz)
├─────────────────────────────────────┤
│   Layer 5: Session Integrity       │ ← Slot tracking
├─────────────────────────────────────┤
│   Layer 6: Multi-Point Saving      │ ← Checkpoint system
└─────────────────────────────────────┘
</code></pre>
<h3>Protection Layers Explained</h3>
<h4>1. Transaction Tracking</h4>
<p><strong>Purpose:</strong> Monitor all player interactions with the inventory</p>
<p><strong>Features:</strong></p>
<ul>
<li>Records every click, drag, shift-click, hotkey swap</li>
<li>Transaction timestamp tracking</li>
<li>Rate limiting: max 50 transactions per second</li>
<li>Pattern analysis for suspicious behavior</li>
</ul>
<p><strong>Detects:</strong></p>
<ul>
<li>Rapid-fire clicking (bot-like behavior)</li>
<li>Impossible transaction sequences</li>
<li>Packet flooding attacks</li>
</ul>
<h4>2. NBT Validation</h4>
<p><strong>Purpose:</strong> Ensure all items have valid data structures</p>
<p><strong>Validates:</strong></p>
<ul>
<li>Display name length (max 256 characters)</li>
<li>Lore lines (max 50 lines, 256 chars each)</li>
<li>Nested shulker boxes (blocked)</li>
<li>Malformed NBT data</li>
</ul>
<p><strong>Prevents:</strong></p>
<ul>
<li>NBT size exploits</li>
<li>Crash items</li>
<li>Nested shulker duplication</li>
</ul>
<h4>3. Inventory Snapshot System</h4>
<p><strong>Purpose:</strong> Detect inventory state manipulation</p>
<p><strong>How it works:</strong></p>
<ul>
<li>Creates SHA-256 hash of inventory on open</li>
<li>Tracks player inventory, shulker contents, ender chest</li>
<li>Maintains history of last 10 states</li>
<li>Compares current state against snapshot</li>
</ul>
<p><strong>Detects:</strong></p>
<ul>
<li>Inventory rollback exploits</li>
<li>Copy-paste manipulation (UIUtils)</li>
<li>Item count increases</li>
<li>Partial inventory restoration</li>
<li>Identical state repetition (&gt;2 times)</li>
</ul>
<h4>4. Continuous Validation</h4>
<p><strong>Purpose:</strong> Real-time monitoring during session</p>
<p><strong>Frequency:</strong> Every tick (20 times per second)</p>
<p><strong>Checks:</strong></p>
<ul>
<li>Shulker still exists in original slot</li>
<li>Shulker hasn't been replaced</li>
<li>Shulker matches original metadata</li>
<li>Session integrity maintained</li>
</ul>
<p><strong>Action on failure:</strong></p>
<ul>
<li>Immediate session termination</li>
<li>No save performed</li>
<li>Player notification</li>
<li>Admin alert</li>
<li>Detailed logging</li>
</ul>
<h4>5. Session Integrity</h4>
<p><strong>Purpose:</strong> Prevent session hijacking and slot swapping</p>
<p><strong>Tracks:</strong></p>
<ul>
<li>Original slot location (main hand, off hand, inventory, ender chest)</li>
<li>Original shulker metadata (type, display name, lore, enchantments)</li>
<li>Session start timestamp</li>
<li>Player UUID</li>
</ul>
<p><strong>Features:</strong></p>
<ul>
<li>200ms cooldown between opens</li>
<li>Prevents concurrent sessions</li>
<li>Slot verification on every save</li>
</ul>
<h4>6. Multi-Point Saving</h4>
<p><strong>Purpose:</strong> Ensure data consistency across saves</p>
<p><strong>Save Points:</strong></p>
<ol>
<li>Auto-save after modifications (2-tick delay)</li>
<li>Manual save on inventory close</li>
<li>Emergency save on damage/teleport</li>
<li>Checkpoint before any modification</li>
</ol>
<p><strong>Rollback Capability:</strong></p>
<ul>
<li>Original contents checkpoint created on open</li>
<li>Rollback to checkpoint if validation fails</li>
<li>No data loss on legitimate use</li>
</ul>
<h3>Detection Examples</h3>
<h4>Example 1: UIUtils Copy-Paste Exploit</h4>
<pre><code>Player: Steve
Action: Used UIUtils to copy items
Detection: Inventory snapshot comparison
├─ Before: 64 diamonds
├─ After: 128 diamonds (inventory + shulker)
├─ Total items increased from 1,234 to 1,298
└─ Result: BLOCKED - Changes not saved
</code></pre>
<h4>Example 2: Shulker Replacement</h4>
<pre><code>Player: Alex
Action: Swapped shulker during session
Detection: Continuous validation (tick 450)
├─ Original: Blue Shulker Box
├─ Current: Red Shulker Box
├─ Session age: 22,500ms
└─ Result: BLOCKED - Session terminated
</code></pre>
<h4>Example 3: Packet Desync</h4>
<pre><code>Player: Mike
Action: Delayed packet sending via mod
Detection: Transaction tracking + session integrity
├─ 73 transactions in 1000ms (suspicious rate)
├─ Shulker not in expected slot
└─ Result: BLOCKED - Pattern flagged
</code></pre>
<h3>What Happens When Duplication is Detected</h3>
<p><strong>Step-by-step:</strong></p>
<ol>
<li>
<p><strong>Immediate Block</strong></p>
<ul>
<li>Save operation cancelled instantly</li>
<li>No data written to shulker NBT</li>
</ul>
</li>
<li>
<p><strong>Session Termination</strong></p>
<ul>
<li>Active session removed from memory</li>
<li>Inventory closed for player</li>
</ul>
</li>
<li>
<p><strong>Detailed Logging</strong></p>
<pre><code>═══════════════════════════════════════════════
ANTI-DUPE SYSTEM TRIGGERED
═══════════════════════════════════════════════
Player: Steve (UUID: xxx-xxx-xxx)
Reason: Inventory manipulation detected
Detection: Snapshot validation failed
Details: Item count increased by 64
Slot Type: MAIN_HAND
Session Age: 15234ms
Location: 100, 64, 200 (world)
═══════════════════════════════════════════════
ACTION: Save blocked, session terminated
═══════════════════════════════════════════════
</code></pre>
</li>
<li>
<p><strong>Admin Notification</strong>
All online players with <code>virtualshulker.admin</code> permission receive:</p>
<pre><code>[ANTI-DUPE] Steve attempted duplication!
Reason: Item count increased by 64
</code></pre>
</li>
<li>
<p><strong>Player Notification</strong>
The player sees:</p>
<pre><code>ANTI-DUPE: Manipulation detected!
Reason: Item count increased by 64
Changes NOT saved!
</code></pre>
</li>
</ol>
<h3>Protected Against</h3>
<p>✅ UIUtils copy-paste exploits<br>
✅ Packet delay manipulation<br>
✅ Inventory rollback attacks<br>
✅ Shulker swapping during session<br>
✅ Nested shulker duplication<br>
✅ NBT size exploits<br>
✅ Concurrent session abuse<br>
✅ Client-server desynchronization<br>
✅ Crash items and malformed NBT<br>
✅ Rapid transaction flooding</p>
<h3>Performance Impact</h3>
<ul>
<li><strong>Validation overhead:</strong> &lt; 0.1ms per tick</li>
<li><strong>Memory usage:</strong> ~500 bytes per active session</li>
<li><strong>CPU impact:</strong> Negligible (&lt;0.5% on average servers)</li>
</ul>
<hr>
<h2>Advanced Features</h2>
<h3>NBT-Only Architecture</h3>
<p>VirtualShulker uses a <strong>pure NBT storage system</strong>:</p>
<p><strong>Benefits:</strong></p>
<ul>
<li>✅ No database required</li>
<li>✅ No external dependencies</li>
<li>✅ No data migration needed</li>
<li>✅ Portable between servers</li>
<li>✅ Backup-friendly (standard world saves)</li>
<li>✅ Zero data loss risk</li>
</ul>
<p><strong>How it works:</strong></p>
<ul>
<li>Contents stored directly in shulker box item metadata</li>
<li>Uses Minecraft's native BlockStateMeta API</li>
<li>Full compatibility with vanilla mechanics</li>
<li>Instant read/write operations</li>
</ul>
<h3>Placed Shulker Protection</h3>
<p>The plugin tracks shulker boxes placed in the world:</p>
<p><strong>Protected actions:</strong></p>
<ul>
<li>Cannot be moved by pistons</li>
<li>Cannot have items piped in/out via hoppers</li>
<li>Contents preserved during explosions</li>
<li>Proper NBT saving when broken</li>
</ul>
<p><strong>Implementation:</strong></p>
<ul>
<li>Location-based tracking registry</li>
<li>Automatic cleanup on break</li>
<li>Explosion handling with NBT preservation</li>
</ul>
<h3>Multi-Inventory Support</h3>
<p>Supports shulker boxes from any inventory:</p>
<ul>
<li>✅ Main hand</li>
<li>✅ Off hand</li>
<li>✅ Player inventory</li>
<li>✅ Ender chest</li>
</ul>
<p>Automatic slot detection and saving to correct location.</p>
<h3>Prevention Systems</h3>
<p><strong>Blocked actions during virtual session:</strong></p>
<ul>
<li>❌ Moving the opened shulker</li>
<li>❌ Dropping the opened shulker</li>
<li>❌ Swapping hands with opened shulker</li>
<li>❌ Hotkey swapping with opened shulker</li>
<li>❌ Placing shulker boxes inside virtual inventory</li>
<li>❌ Shift-clicking shulker boxes</li>
<li>❌ Double-clicking with shulker boxes</li>
<li>❌ Number key swaps involving shulkers</li>
</ul>
<p><strong>Automatic closing triggers:</strong></p>
<ul>
<li>Taking damage</li>
<li>Teleportation</li>
<li>World change</li>
<li>Player death</li>
<li>Server shutdown</li>
<li>Disconnect</li>
</ul>
<h3>Real-Time Validation</h3>
<p><strong>Validation frequency:</strong> Every tick (50ms)</p>
<p><strong>Validates:</strong></p>
<ul>
<li>Shulker still in original slot</li>
<li>Shulker hasn't been modified externally</li>
<li>Session integrity maintained</li>
<li>No suspicious patterns</li>
</ul>
<p><strong>Benefits:</strong></p>
<ul>
<li>Immediate exploit detection</li>
<li>Zero-tolerance policy</li>
<li>Sub-second response time</li>
</ul>
<hr>
<h2>FAQ</h2>
<h3>General Questions</h3>
<p><strong>Q: Does this plugin require a database?</strong><br>
A: No! VirtualShulker uses NBT-only storage. Everything is saved directly in the item data.</p>
<p><strong>Q: Can I use this with other shulker plugins?</strong><br>
A: Generally yes, but test compatibility. VirtualShulker handles its own shulker boxes independently.</p>
<p><strong>Q: Does this work in creative mode?</strong><br>
A: Yes, fully compatible with all game modes.</p>
<p><strong>Q: What happens if the server crashes?</strong><br>
A: Contents are saved on every modification (2-tick delay). At most, you lose the last 0.1 seconds of changes.</p>
<h3>Usage Questions</h3>
<p><strong>Q: Can I open a shulker while another is open?</strong><br>
A: No, only one virtual shulker per player at a time.</p>
<p><strong>Q: Can I place shulker boxes inside the virtual inventory?</strong><br>
A: No, this is blocked to prevent nested shulker exploits.</p>
<p><strong>Q: What happens if I drop the opened shulker?</strong><br>
A: The action is blocked. You must close the inventory first.</p>
<p><strong>Q: Can I use this with ender chests?</strong><br>
A: Yes, shulker boxes in ender chests work perfectly.</p>
<h3>Permission Questions</h3>
<p><strong>Q: How do I let everyone use virtual shulkers?</strong><br>
A: Set <code>permissions.use: ""</code> in config.yml.</p>
<p><strong>Q: Can I restrict usage to specific worlds?</strong><br>
A: Use your permission plugin's world-specific permissions or install a world guard plugin.</p>
<p><strong>Q: How do I give admin permissions?</strong><br>
A: Grant <code>virtualshulker.admin</code> permission via your permission plugin.</p>
<h3>Anti-Duplication Questions</h3>
<p><strong>Q: Will legitimate players be flagged?</strong><br>
A: No. The system is designed to only flag impossible actions (item count increases, inventory rollbacks, etc.).</p>
<p><strong>Q: What if I'm falsely flagged?</strong><br>
A: Report it as a bug with logs. The system is extensively tested but we continuously improve detection accuracy.</p>
<p><strong>Q: Can I disable anti-duplication?</strong><br>
A: No, it's a core feature and cannot be disabled. However, it doesn't interfere with normal gameplay.</p>
<p><strong>Q: Does this prevent ALL duplication methods?</strong><br>
A: It prevents all known client-side methods (UIUtils, packet delay, etc.). Server-side duplication bugs in Paper/Spigot are out of scope.</p>
<h3>Technical Questions</h3>
<p><strong>Q: What's the performance impact?</strong><br>
A: Minimal. &lt; 0.1ms validation per tick, negligible CPU usage.</p>
<p><strong>Q: How much RAM does this use?</strong><br>
A: About 500 bytes per active session. With 100 concurrent sessions, that's ~50KB.</p>
<p><strong>Q: Can this cause lag?</strong><br>
A: No. All operations are optimized and asynchronous where possible.</p>
<p><strong>Q: Is the source code available?</strong><br>
A: Yes, it's open source on GitHub.</p>
<hr>
<h2>Troubleshooting</h2>
<h3>Common Issues</h3>
<h4>Issue: "You don't have permission" message</h4>
<p><strong>Cause:</strong> Permission not granted or misconfigured</p>
<p><strong>Solution:</strong></p>
<ol>
<li>Check <code>config.yml</code> - if <code>permissions.use</code> is set to a permission node, you need to grant it</li>
<li>Grant the permission via your permission plugin:
<pre><code class="language-bash">/lp user YourName permission set virtualshulker.use true
</code></pre></li>
<li>Or set <code>permissions.use: ""</code> in config to allow everyone</li>
</ol>
<h4>Issue: Shulker won't open when shift-right-clicking</h4>
<p><strong>Possible causes:</strong></p>
<ol>
<li><strong>Not holding a shulker box</strong> - Make sure it's in main hand or off hand</li>
<li><strong>Not shift-clicking</strong> - You must hold shift while right-clicking</li>
<li><strong>Clicking on a block</strong> - Try clicking in the air or on a non-interactive block</li>
<li><strong>Permission issue</strong> - See above</li>
<li><strong>Cooldown</strong> - Wait 200ms between opens</li>
</ol>
<p><strong>Debug steps:</strong></p>
<pre><code class="language-bash">/vs debug YourName
</code></pre>
<p>Check if "Loading: true" - if stuck, use <code>/vs cleanup YourName</code></p>
<h4>Issue: Changes not being saved</h4>
<p><strong>Possible causes:</strong></p>
<ol>
<li><strong>Anti-duplication triggered</strong> - Check console for logs</li>
<li><strong>Shulker moved/replaced</strong> - Don't move the shulker while it's open</li>
<li><strong>Server crash</strong> - At most 0.1 seconds of changes can be lost</li>
</ol>
<p><strong>Check logs for:</strong></p>
<pre><code>ANTI-DUPE SYSTEM TRIGGERED
</code></pre>
<h4>Issue: "Cannot move the opened shulker" message</h4>
<p><strong>This is intentional!</strong> You cannot move a shulker while it's open.</p>
<p><strong>Solution:</strong> Close the inventory first (ESC), then move it.</p>
<h4>Issue: Session stuck/won't close</h4>
<p><strong>Solution:</strong></p>
<pre><code class="language-bash">/vs cleanup PlayerName
</code></pre>
<p>This force-closes the session and cleans up the player's state.</p>
<h3>Getting Help</h3>
<p><strong>Before reporting a bug:</strong></p>
<ol>
<li>Check console for errors</li>
<li>Try <code>/vs cleanup</code> for stuck sessions</li>
<li>Verify configuration is correct</li>
<li>Test with minimal plugins to rule out conflicts</li>
</ol>
<p><strong>Include in bug reports:</strong></p>
<ol>
<li>Full server log (use pastebin)</li>
<li>VirtualShulker version</li>
<li>Server software and version (Paper 1.21.8, etc.)</li>
<li>Steps to reproduce</li>
<li>Output of <code>/vs debug</code></li>
</ol>
<h3>Debug Information</h3>
<p><strong>Enable debug logging:</strong></p>
<p>Add to <code>bukkit.yml</code>:</p>
<pre><code class="language-yaml">settings:
  plugin-logging:
    VirtualShulker: FINE
</code></pre>
<p>This will log all operations to console.</p>
<p><strong>Check session state:</strong></p>
<pre><code class="language-bash">/vs debug PlayerName
</code></pre>
<p><strong>View statistics:</strong></p>
<pre><code class="language-bash">/vs stats
</code></pre>
<p><strong>Force cleanup:</strong></p>
<pre><code class="language-bash">/vs cleanup PlayerName
</code></pre>
<h3>Performance Issues</h3>
<p>If experiencing lag with VirtualShulker:</p>
<ol>
<li>
<p><strong>Check active sessions:</strong> <code>/vs stats</code></p>
<ul>
<li>Normal: &lt; 20 active sessions per 100 players</li>
<li>High: &gt; 50 active sessions per 100 players</li>
</ul>
</li>
<li>
<p><strong>Check console for spam:</strong></p>
<ul>
<li>If seeing constant validation failures, investigate player behavior</li>
</ul>
</li>
<li>
<p><strong>Monitor server TPS:</strong></p>
<pre><code class="language-bash">/tps
</code></pre>
<p>VirtualShulker should not significantly impact TPS</p>
</li>
<li>
<p><strong>Check plugin conflicts:</strong></p>
<ul>
<li>Try disabling other inventory plugins temporarily</li>
</ul>
</li>
</ol>
<hr>
<h2>Contributing</h2>
<p>We welcome contributions to VirtualShulker!</p>
<h3>How to Contribute</h3>
<ol>
<li><strong>Fork the repository</strong> on GitHub</li>
<li><strong>Create a feature branch</strong> from <code>main</code>
<pre><code class="language-bash">git checkout -b feature/your-feature-name
</code></pre></li>
<li><strong>Make your changes</strong> and test thoroughly</li>
<li><strong>Commit with clear messages</strong>
<pre><code class="language-bash">git commit -m "Add: Description of your feature"
</code></pre></li>
<li><strong>Push to your fork</strong>
<pre><code class="language-bash">git push origin feature/your-feature-name
</code></pre></li>
<li><strong>Submit a Pull Request</strong> with detailed description</li>
</ol>
<h3>Contribution Guidelines</h3>
<ul>
<li>Follow existing code style</li>
<li>Add comments for complex logic</li>
<li>Test all changes thoroughly</li>
<li>Update documentation if needed</li>
<li>One feature per pull request</li>
</ul>
<h3>Reporting Bugs</h3>
<p><strong>Create an issue on GitHub with:</strong></p>
<ul>
<li>Clear title describing the bug</li>
<li>Steps to reproduce</li>
<li>Expected behavior vs actual behavior</li>
<li>Server version and plugin version</li>
<li>Full error logs (use pastebin)</li>
<li>Any relevant screenshots</li>
</ul>
<h3>Suggesting Features</h3>
<p><strong>Create an issue on GitHub with:</strong></p>
<ul>
<li>Clear description of the feature</li>
<li>Use case / why it's needed</li>
<li>Possible implementation approach</li>
<li>Any mockups or examples</li>
</ul>
<h3>Code of Conduct</h3>
<ul>
<li>Be respectful and constructive</li>
<li>Help others when possible</li>
<li>Follow the contribution guidelines</li>
<li>No spam or self-promotion</li>
</ul>
<hr>
<h2>Support</h2>
<h3>Getting Help</h3>
<p><strong>For help and support:</strong></p>
<ol>
<li><strong>Read this wiki</strong> - Most questions are answered here</li>
<li><strong>Check FAQ section</strong> - Common issues and solutions</li>
<li><strong>Search existing issues</strong> on GitHub</li>
<li><strong>Create a new issue</strong> if your problem isn't covered</li>
</ol>
<h3>Issue Tracker</h3>
<p>Report bugs and request features on GitHub:<br>
<a href="https://github.com/MathsAnalysis/VirtualShulker/issues">https://github.com/MathsAnalysis/VirtualShulker/issues</a></p>
<h3>Community</h3>
<ul>
<li><strong>GitHub Discussions:</strong> Ask questions and share configurations</li>
<li><strong>Issue Tracker:</strong> Report bugs and request features</li>
<li><strong>Pull Requests:</strong> Contribute code and improvements</li>
</ul>
<h3>Commercial Support</h3>
<p>For commercial support, server setup assistance, or custom modifications, contact the author via GitHub.</p>
<hr>
<h2>Additional Resources</h2>
<h3>Links</h3>
<ul>
<li><strong>GitHub Repository:</strong> <a href="https://github.com/MathsAnalysis/VirtualShulker">https://github.com/MathsAnalysis/VirtualShulker</a></li>
<li><strong>Issue Tracker:</strong> <a href="https://github.com/MathsAnalysis/VirtualShulker/issues">https://github.com/MathsAnalysis/VirtualShulker/issues</a></li>
<li><strong>Latest Release:</strong> <a href="https://github.com/MathsAnalysis/VirtualShulker/releases/latest">https://github.com/MathsAnalysis/VirtualShulker/releases/latest</a></li>
</ul>
<h3>Related Documentation</h3>
<ul>
<li><a href="https://docs.advntr.dev/minimessage/format.html">MiniMessage Format</a></li>
<li><a href="https://papermc.io/javadocs">Paper API Documentation</a></li>
<li><a href="https://hub.spigotmc.org/javadocs/spigot/">Spigot API Reference</a></li>
</ul>
<hr>
<p><strong>Thank you for using VirtualShulker!</strong></p>
<p><em>Last updated: December 2024</em></p></body></html><!--EndFragment-->
</body>
</html># VirtualShulker Wiki

Welcome to the official documentation for the VirtualShulker plugin. Here you'll find setup instructions, usage guides, command references, and customization tips for VirtualShulker.

---

## Table of Contents

* [[Getting Started](https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#getting-started)](#getting-started)
* [[How It Works](https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#how-it-works)](#how-it-works)
* [[Commands](https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#commands)](#commands)
* [[Permissions](https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#permissions)](#permissions)
* [[Configuration](https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#configuration)](#configuration)
* [[Anti-Duplication System](https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#anti-duplication-system)](#anti-duplication-system)
* [[Advanced Features](https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#advanced-features)](#advanced-features)
* [[FAQ](https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#faq)](#faq)
* [[Troubleshooting](https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#troubleshooting)](#troubleshooting)
* [[Contributing](https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#contributing)](#contributing)
* [[Support](https://claude.ai/chat/e4d4a008-bb0b-46bd-ae64-9470731b9c37#support)](#support)

---

## Getting Started

VirtualShulker allows Minecraft players to access shulker box inventories directly from their inventory without needing to place them in the world. The plugin features a cutting-edge anti-duplication system with multiple security layers.

### System Requirements

* **Minecraft Version:** 1.21.8+
* **Server Software:** Paper/Purpur (recommended) or Spigot
* **Java Version:** 21+

### Installation

1. Download the latest release from [[GitHub Releases](https://github.com/MathsAnalysis/VirtualShulker/releases)](https://github.com/MathsAnalysis/VirtualShulker/releases)
2. Place the `vshulker.jar` file in your server's `plugins` folder
3. Restart your Minecraft server
4. The plugin will automatically create a `VirtualShulker` folder with `config.yml`
5. (Optional) Customize the configuration and reload with `/vs reload`

### First Use

1. Get a shulker box (any color)
2. Hold it in your main hand or off hand
3. **Shift + Right Click** to open the virtual inventory
4. Modify contents as needed
5. Close the inventory (ESC) to save changes

---

## How It Works

### Opening Virtual Shulker Boxes

**Method:** Hold a shulker box and press **Shift + Right Click**

The plugin will:
- Validate the shulker box and its contents (NBT validation)
- Create a snapshot of your inventory state
- Open a virtual inventory with the shulker's contents
- Start continuous session validation (every tick)

### Automatic Closing

The virtual shulker will automatically close when:
- You take damage
- You teleport or change worlds
- You disconnect from the server
- You die
- The system detects manipulation attempts

### Content Saving

**Auto-save triggers:**
- Every inventory modification (2-tick delay for batching)
- When closing the inventory
- During session validation checks

**Security checks before saving:**
- Transaction pattern analysis
- Inventory snapshot comparison
- NBT validation
- Impossible modification detection

> ⚠️ **Important:** If the anti-duplication system detects suspicious activity, changes will NOT be saved and you'll receive a notification.

---

## Commands

All commands support the `/vs` alias as a shortcut for `/virtualshulker`.

### Available Commands

| Command | Permission Required | Description |
|---------|---------------------|-------------|
| `/vs help` | `virtualshulker.command.help` | Display all available commands |
| `/vs reload` | `virtualshulker.command.reload` | Reload plugin configuration |
| `/vs debug [player]` | `virtualshulker.command.debug` | Show debug information for a player |
| `/vs cleanup [player]` | `virtualshulker.command.cleanup` | Force cleanup player session state |
| `/vs stats` | `virtualshulker.command.stats` | Display system statistics |

> **Note:** All admin commands (`reload`, `debug`, `cleanup`, `stats`) default to OP-only unless explicitly granted.

### Command Examples

```bash
# View server statistics
/vs stats

# Debug your own session
/vs debug

# Debug another player's session
/vs debug Steve

# Force cleanup if a player is stuck
/vs cleanup Steve

# Reload configuration after editing config.yml
/vs reload
```

### Command Output Examples

**`/vs stats` output:**
```
╔═══════════════════════════════════════╗
║    VIRTUALSHULKER STATISTICS         ║
╠═══════════════════════════════════════╣
  Online players: 5
  Active sessions: 2
  System: NBT-ONLY (Direct Save)
  Database: NONE
  Cache: NONE
╚═══════════════════════════════════════╝
```

**`/vs debug Steve` output:**
```
╔═══════════════════════════════════════╗
║  DEBUG INFO: Steve                    ║
╠═══════════════════════════════════════╣
  Shulker open: true
  Loading: false
╚═══════════════════════════════════════╝
```

---

## 🔐 Permissions

VirtualShulker uses a granular permission system that allows fine-tuned control over who can access which features.

### Permission Overview

| Permission | Description | Default |
|------------|-------------|---------|
| **Core Permissions** | | |
| `virtualshulker.use` | Open virtual shulker boxes (Shift + Right Click) | Configurable |
| **Command Permissions** | | |
| `virtualshulker.command.use` | Access to base `/vs` command | Everyone |
| `virtualshulker.command.help` | Access to `/vs help` command | Everyone |
| `virtualshulker.command.reload` | Access to `/vs reload` command | OP only |
| `virtualshulker.command.debug` | Access to `/vs debug` command | OP only |
| `virtualshulker.command.cleanup` | Access to `/vs cleanup` command | OP only |
| `virtualshulker.command.stats` | Access to `/vs stats` command | OP only |
| **Wildcard Permissions** | | |
| `virtualshulker.*` | All permissions (core + commands) | OP only |
| `virtualshulker.command.*` | All command permissions | OP only |

---

### Core Permission: Virtual Shulker Usage

The `virtualshulker.use` permission controls who can open virtual shulker boxes.

**Configuration in `config.yml`:**

```yaml
permissions:
  use: ""  # Empty = everyone can use (no permission required)
  # OR
  use: "virtualshulker.use"  # Specific permission required
```

**Option 1: Allow Everyone (Recommended for most servers)**

```yaml
permissions:
  use: ""
```

No permission management needed - all players can use virtual shulkers.

**Option 2: Permission-Based Access**

```yaml
permissions:
  use: "virtualshulker.use"
```

Then grant the permission:

```bash
# LuckPerms
/lp group default permission set virtualshulker.use true

# PermissionsEx
/pex group default add virtualshulker.use
```

---

### Command Permissions

Each command has its own permission for granular access control.

#### Public Commands
These commands are accessible to everyone by default:

- `virtualshulker.command.use` - Base command access
- `virtualshulker.command.help` - View help menu

#### Admin Commands
These commands require explicit permission (OP by default):

- `virtualshulker.command.reload` - Reload plugin configuration
- `virtualshulker.command.debug` - View player debug information  
- `virtualshulker.command.cleanup` - Force cleanup player sessions
- `virtualshulker.command.stats` - View system statistics

---

### Permission Setup Examples

#### Basic Setup: Everyone Can Use Virtual Shulkers

```yaml
# config.yml
permissions:
  use: ""
```

```bash
# No additional permissions needed!
```

✅ **Result:** All players can open virtual shulkers, only OPs can use admin commands.

---

#### Intermediate Setup: Permission-Based with Moderators

```bash
# Everyone can use virtual shulkers
/lp group default permission set virtualshulker.use true

# Moderators can view stats and debug
/lp group moderator permission set virtualshulker.command.stats true
/lp group moderator permission set virtualshulker.command.debug true

# Admins get full access
/lp group admin permission set virtualshulker.* true
```

✅ **Result:** 
- Default players: Can use virtual shulkers
- Moderators: Can use + view stats/debug
- Admins: Full access to everything

---

#### Advanced Setup: Granular Control

```bash
# Helper staff can only cleanup stuck players
/lp group helper permission set virtualshulker.command.cleanup true

# Moderators get stats + debug
/lp group moderator permission set virtualshulker.command.stats true
/lp group moderator permission set virtualshulker.command.debug true

# Senior mods can reload config
/lp group seniormod permission set virtualshulker.command.reload true

# Admins get everything
/lp group admin permission set virtualshulker.* true
```

✅ **Result:** Each rank has exactly the permissions they need.

---

### Wildcard Permissions

Use wildcards for easier permission management:

| Wildcard | Grants | Use Case |
|----------|--------|----------|
| `virtualshulker.*` | **Everything** (use + all commands) | Admin groups |
| `virtualshulker.command.*` | **All commands** (but not use) | Command-only access |

**Examples:**

```bash
# Give admin group full access
/lp group admin permission set virtualshulker.* true

# Give moderator group all commands but not use
/lp group moderator permission set virtualshulker.command.* true

# Give specific player full access
/lp user Steve permission set virtualshulker.* true
```

---

### Quick Reference Commands

**Grant to Groups:**

```bash
# Everyone can use virtual shulkers
/lp group default permission set virtualshulker.use true

# Admins get full access
/lp group admin permission set virtualshulker.* true

# Moderators get all commands
/lp group moderator permission set virtualshulker.command.* true
```

**Grant to Players:**

```bash
# Give player ability to use virtual shulkers
/lp user PlayerName permission set virtualshulker.use true

# Give player full access
/lp user PlayerName permission set virtualshulker.* true

# Give player specific command
/lp user PlayerName permission set virtualshulker.command.debug true
```

**Remove Permissions:**

```bash
# Remove from player
/lp user PlayerName permission unset virtualshulker.use

# Remove from group
/lp group default permission unset virtualshulker.use
```

---

### Permission Troubleshooting

**Problem:** Player can't open virtual shulkers

**Solutions:**
1. Check `config.yml` - if `use: "virtualshulker.use"`, player needs the permission
2. Grant permission: `/lp user PlayerName permission set virtualshulker.use true`
3. Or set `use: ""` in config to allow everyone

**Problem:** Admin can't use commands

**Solutions:**
1. Make sure they're OP: `/op PlayerName`
2. Or grant specific permission: `/lp user PlayerName permission set virtualshulker.command.reload true`
3. Or grant all: `/lp user PlayerName permission set virtualshulker.* true`

**Problem:** Commands work but can't open shulkers

**Solution:** The `use` permission is separate from command permissions. Grant `virtualshulker.use`.

---

### Backwards Compatibility

The legacy `virtualshulker.admin` permission from older versions is still supported but deprecated.

**Old way (still works):**
```bash
/lp group admin permission set virtualshulker.admin true
```

**New way (recommended):**
```bash
/lp group admin permission set virtualshulker.* true
# or for specific commands:
/lp group admin permission set virtualshulker.command.* true
```

> ℹ️ **Note:** The new permission system provides better control. We recommend migrating to the new permissions for more flexibility.

---

## Configuration

The configuration file is located at `plugins/VirtualShulker/config.yml`.

### Complete Configuration File

```yaml
# VirtualShulker Configuration

shulker:
  # Inventory size (must be multiple of 9: 9, 18, 27, 36, 45, 54)
  size: 27
  
  # Inventory title (supports [MiniMessage](https://docs.advntr.dev/minimessage/format.html) format)
  title: "<gold><bold>Virtual Shulker"

# Messages (support MiniMessage and legacy color codes)
messages:
  opened: "<green>Shulker opened!"
  closed: "<red>Shulker closed!"
  closed-damage: "<red>Shulker automatically closed due to damage!"
  no-permission: "<red>You don't have permission to use this command!"
  reload: "<green>Plugin reloaded successfully!"

# Permissions
permissions:
  # Permission to use virtual shulkers (shift + right-click)
  # Options:
  #   ""  or "*"                 = Everyone can use (no permission required)
  #   "virtualshulker.use"       = Requires specific permission
  use: ""
  
  # Permission for admin commands (always required)
  admin: "virtualshulker.admin"
```

### Configuration Options Explained

#### `shulker.size`
The number of slots in the virtual inventory.
- **Valid values:** 9, 18, 27, 36, 45, 54 (multiples of 9)
- **Default:** 27 (same as standard shulker box)
- **Note:** This only affects the GUI size, not the actual storage capacity

#### `shulker.title`
The title displayed at the top of the virtual inventory.
- **Format:** MiniMessage or legacy color codes
- **Default:** `<gold><bold>Virtual Shulker`
- **Examples:**
  ```yaml
  title: "<gradient:red:blue>Rainbow Shulker"
  title: "<green>✦ Storage Box ✦"
  title: "§6§lShulker Box"
  ```

#### `messages.*`
Customizable messages shown to players.
- **Format:** MiniMessage (`<color>`) or legacy codes (`§`, `&`)
- **Default:** Italian messages (can be changed to any language)

#### `permissions.use`
Controls who can open virtual shulkers.
- `""` or `"*"` = No permission required (everyone)
- `"virtualshulker.use"` = Requires specific permission

#### `permissions.admin`
Controls access to admin commands.
- **Always required** regardless of use permission
- **Default:** `virtualshulker.admin`

### MiniMessage Formatting Guide

The plugin uses [MiniMessage](https://docs.advntr.dev/minimessage/format.html) for text formatting:

**Colors:**
```yaml
"<black>Black"
"<dark_blue>Dark Blue"
"<dark_green>Dark Green"
"<dark_aqua>Dark Aqua"
"<dark_red>Dark Red"
"<dark_purple>Dark Purple"
"<gold>Gold"
"<gray>Gray"
"<dark_gray>Dark Gray"
"<blue>Blue"
"<green>Green"
"<aqua>Aqua"
"<red>Red"
"<light_purple>Light Purple"
"<yellow>Yellow"
"<white>White"
```

**Formatting:**
```yaml
"<bold>Bold Text"
"<italic>Italic Text"
"<underline>Underlined Text"
"<strikethrough>Strikethrough"
"<obfuscated>Obfuscated"
```

**Combined:**
```yaml
"<gold><bold>Golden Bold"
"<red><italic>Red Italic"
"<gradient:red:blue>Rainbow Gradient"
"<rainbow>Rainbow Text"
```

### Legacy Color Codes

Also supports legacy `§` and `&` color codes:
```yaml
"§6§lGolden Bold"
"&c&oRed Italic"
```

---

## Anti-Duplication System

VirtualShulker features one of the most advanced anti-duplication systems available for Minecraft plugins, with **6 independent security layers**.

### Security Architecture

```
┌─────────────────────────────────────┐
│   Layer 1: Transaction Tracking     │ ← Records every action
├─────────────────────────────────────┤
│   Layer 2: NBT Validation           │ ← Validates item data
├─────────────────────────────────────┤
│   Layer 3: Inventory Snapshot       │ ← SHA-256 hashing
├─────────────────────────────────────┤
│   Layer 4: Continuous Validation    │ ← Every tick (20Hz)
├─────────────────────────────────────┤
│   Layer 5: Session Integrity        │ ← Slot tracking
├─────────────────────────────────────┤
│   Layer 6: Multi-Point Saving       │ ← Checkpoint system
└─────────────────────────────────────┘
```

### Protection Layers Explained

#### 1. Transaction Tracking
**Purpose:** Monitor all player interactions with the inventory

**Features:**
- Records every click, drag, shift-click, hotkey swap
- Transaction timestamp tracking
- Rate limiting: max 50 transactions per second
- Pattern analysis for suspicious behavior

**Detects:**
- Rapid-fire clicking (bot-like behavior)
- Impossible transaction sequences
- Packet flooding attacks

#### 2. NBT Validation
**Purpose:** Ensure all items have valid data structures

**Validates:**
- Display name length (max 256 characters)
- Lore lines (max 50 lines, 256 chars each)
- Nested shulker boxes (blocked)
- Malformed NBT data

**Prevents:**
- NBT size exploits
- Crash items
- Nested shulker duplication

#### 3. Inventory Snapshot System
**Purpose:** Detect inventory state manipulation

**How it works:**
- Creates SHA-256 hash of inventory on open
- Tracks player inventory, shulker contents, ender chest
- Maintains history of last 10 states
- Compares current state against snapshot

**Detects:**
- Inventory rollback exploits
- Copy-paste manipulation (UIUtils)
- Item count increases
- Partial inventory restoration
- Identical state repetition (>2 times)

#### 4. Continuous Validation
**Purpose:** Real-time monitoring during session

**Frequency:** Every tick (20 times per second)

**Checks:**
- Shulker still exists in original slot
- Shulker hasn't been replaced
- Shulker matches original metadata
- Session integrity maintained

**Action on failure:**
- Immediate session termination
- No save performed
- Player notification
- Admin alert
- Detailed logging

#### 5. Session Integrity
**Purpose:** Prevent session hijacking and slot swapping

**Tracks:**
- Original slot location (main hand, off hand, inventory, ender chest)
- Original shulker metadata (type, display name, lore, enchantments)
- Session start timestamp
- Player UUID

**Features:**
- 200ms cooldown between opens
- Prevents concurrent sessions
- Slot verification on every save

#### 6. Multi-Point Saving
**Purpose:** Ensure data consistency across saves

**Save Points:**
1. Auto-save after modifications (2-tick delay)
2. Manual save on inventory close
3. Emergency save on damage/teleport
4. Checkpoint before any modification

**Rollback Capability:**
- Original contents checkpoint created on open
- Rollback to checkpoint if validation fails
- No data loss on legitimate use

### Detection Examples

#### Example 1: UIUtils Copy-Paste Exploit
```
Player: Steve
Action: Used UIUtils to copy items
Detection: Inventory snapshot comparison
├─ Before: 64 diamonds
├─ After: 128 diamonds (inventory + shulker)
├─ Total items increased from 1,234 to 1,298
└─ Result: BLOCKED - Changes not saved
```

#### Example 2: Shulker Replacement
```
Player: Alex
Action: Swapped shulker during session
Detection: Continuous validation (tick 450)
├─ Original: Blue Shulker Box
├─ Current: Red Shulker Box
├─ Session age: 22,500ms
└─ Result: BLOCKED - Session terminated
```

#### Example 3: Packet Desync
```
Player: Mike
Action: Delayed packet sending via mod
Detection: Transaction tracking + session integrity
├─ 73 transactions in 1000ms (suspicious rate)
├─ Shulker not in expected slot
└─ Result: BLOCKED - Pattern flagged
```

### What Happens When Duplication is Detected

**Step-by-step:**

1. **Immediate Block**
   - Save operation cancelled instantly
   - No data written to shulker NBT

2. **Session Termination**
   - Active session removed from memory
   - Inventory closed for player

3. **Detailed Logging**
   ```
   ═══════════════════════════════════════════════
   ANTI-DUPE SYSTEM TRIGGERED
   ═══════════════════════════════════════════════
   Player: Steve (UUID: xxx-xxx-xxx)
   Reason: Inventory manipulation detected
   Detection: Snapshot validation failed
   Details: Item count increased by 64
   Slot Type: MAIN_HAND
   Session Age: 15234ms
   Location: 100, 64, 200 (world)
   ═══════════════════════════════════════════════
   ACTION: Save blocked, session terminated
   ═══════════════════════════════════════════════
   ```

4. **Admin Notification**
   All online players with `virtualshulker.admin` permission receive:
   ```
   [ANTI-DUPE] Steve attempted duplication!
   Reason: Item count increased by 64
   ```

5. **Player Notification**
   The player sees:
   ```
   ANTI-DUPE: Manipulation detected!
   Reason: Item count increased by 64
   Changes NOT saved!
   ```

### Protected Against

✅ UIUtils copy-paste exploits  
✅ Packet delay manipulation  
✅ Inventory rollback attacks  
✅ Shulker swapping during session  
✅ Nested shulker duplication  
✅ NBT size exploits  
✅ Concurrent session abuse  
✅ Client-server desynchronization  
✅ Crash items and malformed NBT  
✅ Rapid transaction flooding  

### Performance Impact

- **Validation overhead:** < 0.1ms per tick
- **Memory usage:** ~500 bytes per active session
- **CPU impact:** Negligible (<0.5% on average servers)

---

## Advanced Features

### NBT-Only Architecture

VirtualShulker uses a **pure NBT storage system**:

**Benefits:**
- ✅ No database required
- ✅ No external dependencies
- ✅ No data migration needed
- ✅ Portable between servers
- ✅ Backup-friendly (standard world saves)
- ✅ Zero data loss risk

**How it works:**
- Contents stored directly in shulker box item metadata
- Uses Minecraft's native BlockStateMeta API
- Full compatibility with vanilla mechanics
- Instant read/write operations

### Placed Shulker Protection

The plugin tracks shulker boxes placed in the world:

**Protected actions:**
- Cannot be moved by pistons
- Cannot have items piped in/out via hoppers
- Contents preserved during explosions
- Proper NBT saving when broken

**Implementation:**
- Location-based tracking registry
- Automatic cleanup on break
- Explosion handling with NBT preservation

### Multi-Inventory Support

Supports shulker boxes from any inventory:
- ✅ Main hand
- ✅ Off hand
- ✅ Player inventory
- ✅ Ender chest

Automatic slot detection and saving to correct location.

### Prevention Systems

**Blocked actions during virtual session:**
- ❌ Moving the opened shulker
- ❌ Dropping the opened shulker
- ❌ Swapping hands with opened shulker
- ❌ Hotkey swapping with opened shulker
- ❌ Placing shulker boxes inside virtual inventory
- ❌ Shift-clicking shulker boxes
- ❌ Double-clicking with shulker boxes
- ❌ Number key swaps involving shulkers

**Automatic closing triggers:**
- Taking damage
- Teleportation
- World change
- Player death
- Server shutdown
- Disconnect

### Real-Time Validation

**Validation frequency:** Every tick (50ms)

**Validates:**
- Shulker still in original slot
- Shulker hasn't been modified externally
- Session integrity maintained
- No suspicious patterns

**Benefits:**
- Immediate exploit detection
- Zero-tolerance policy
- Sub-second response time

---

## FAQ

### General Questions

**Q: Does this plugin require a database?**  
A: No! VirtualShulker uses NBT-only storage. Everything is saved directly in the item data.

**Q: Can I use this with other shulker plugins?**  
A: Generally yes, but test compatibility. VirtualShulker handles its own shulker boxes independently.

**Q: Does this work in creative mode?**  
A: Yes, fully compatible with all game modes.

**Q: What happens if the server crashes?**  
A: Contents are saved on every modification (2-tick delay). At most, you lose the last 0.1 seconds of changes.

### Usage Questions

**Q: Can I open a shulker while another is open?**  
A: No, only one virtual shulker per player at a time.

**Q: Can I place shulker boxes inside the virtual inventory?**  
A: No, this is blocked to prevent nested shulker exploits.

**Q: What happens if I drop the opened shulker?**  
A: The action is blocked. You must close the inventory first.

**Q: Can I use this with ender chests?**  
A: Yes, shulker boxes in ender chests work perfectly.

### Permission Questions

**Q: How do I let everyone use virtual shulkers?**  
A: Set `permissions.use: ""` in config.yml.

**Q: Can I restrict usage to specific worlds?**  
A: Use your permission plugin's world-specific permissions or install a world guard plugin.

**Q: How do I give admin permissions?**  
A: Grant `virtualshulker.admin` permission via your permission plugin.

### Anti-Duplication Questions

**Q: Will legitimate players be flagged?**  
A: No. The system is designed to only flag impossible actions (item count increases, inventory rollbacks, etc.).

**Q: What if I'm falsely flagged?**  
A: Report it as a bug with logs. The system is extensively tested but we continuously improve detection accuracy.

**Q: Can I disable anti-duplication?**  
A: No, it's a core feature and cannot be disabled. However, it doesn't interfere with normal gameplay.

**Q: Does this prevent ALL duplication methods?**  
A: It prevents all known client-side methods (UIUtils, packet delay, etc.). Server-side duplication bugs in Paper/Spigot are out of scope.

### Technical Questions

**Q: What's the performance impact?**  
A: Minimal. < 0.1ms validation per tick, negligible CPU usage.

**Q: How much RAM does this use?**  
A: About 500 bytes per active session. With 100 concurrent sessions, that's ~50KB.

**Q: Can this cause lag?**  
A: No. All operations are optimized and asynchronous where possible.

**Q: Is the source code available?**  
A: Yes, it's open source on GitHub.

---

## Troubleshooting

### Common Issues

#### Issue: "You don't have permission" message

**Cause:** Permission not granted or misconfigured

**Solution:**
1. Check `config.yml` - if `permissions.use` is set to a permission node, you need to grant it
2. Grant the permission via your permission plugin:
   ```bash
   /lp user YourName permission set virtualshulker.use true
   ```
3. Or set `permissions.use: ""` in config to allow everyone

#### Issue: Shulker won't open when shift-right-clicking

**Possible causes:**
1. **Not holding a shulker box** - Make sure it's in main hand or off hand
2. **Not shift-clicking** - You must hold shift while right-clicking
3. **Clicking on a block** - Try clicking in the air or on a non-interactive block
4. **Permission issue** - See above
5. **Cooldown** - Wait 200ms between opens

**Debug steps:**
```bash
/vs debug YourName
```
Check if "Loading: true" - if stuck, use `/vs cleanup YourName`

#### Issue: Changes not being saved

**Possible causes:**
1. **Anti-duplication triggered** - Check console for logs
2. **Shulker moved/replaced** - Don't move the shulker while it's open
3. **Server crash** - At most 0.1 seconds of changes can be lost

**Check logs for:**
```
ANTI-DUPE SYSTEM TRIGGERED
```

#### Issue: "Cannot move the opened shulker" message

**This is intentional!** You cannot move a shulker while it's open.

**Solution:** Close the inventory first (ESC), then move it.

#### Issue: Session stuck/won't close

**Solution:**
```bash
/vs cleanup PlayerName
```

This force-closes the session and cleans up the player's state.

### Getting Help

**Before reporting a bug:**
1. Check console for errors
2. Try `/vs cleanup` for stuck sessions
3. Verify configuration is correct
4. Test with minimal plugins to rule out conflicts

**Include in bug reports:**
1. Full server log (use pastebin)
2. VirtualShulker version
3. Server software and version (Paper 1.21.8, etc.)
4. Steps to reproduce
5. Output of `/vs debug`

### Debug Information

**Enable debug logging:**

Add to `bukkit.yml`:
```yaml
settings:
  plugin-logging:
    VirtualShulker: FINE
```

This will log all operations to console.

**Check session state:**
```bash
/vs debug PlayerName
```

**View statistics:**
```bash
/vs stats
```

**Force cleanup:**
```bash
/vs cleanup PlayerName
```

### Performance Issues

If experiencing lag with VirtualShulker:

1. **Check active sessions:** `/vs stats`
   - Normal: < 20 active sessions per 100 players
   - High: > 50 active sessions per 100 players

2. **Check console for spam:**
   - If seeing constant validation failures, investigate player behavior

3. **Monitor server TPS:**
   ```bash
   /tps
   ```
   VirtualShulker should not significantly impact TPS

4. **Check plugin conflicts:**
   - Try disabling other inventory plugins temporarily

---

## Contributing

We welcome contributions to VirtualShulker!

### How to Contribute

1. **Fork the repository** on GitHub
2. **Create a feature branch** from `main`
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes** and test thoroughly
4. **Commit with clear messages**
   ```bash
   git commit -m "Add: Description of your feature"
   ```
5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```
6. **Submit a Pull Request** with detailed description

### Contribution Guidelines

- Follow existing code style
- Add comments for complex logic
- Test all changes thoroughly
- Update documentation if needed
- One feature per pull request

### Reporting Bugs

**Create an issue on GitHub with:**
- Clear title describing the bug
- Steps to reproduce
- Expected behavior vs actual behavior
- Server version and plugin version
- Full error logs (use pastebin)
- Any relevant screenshots

### Suggesting Features

**Create an issue on GitHub with:**
- Clear description of the feature
- Use case / why it's needed
- Possible implementation approach
- Any mockups or examples

### Code of Conduct

- Be respectful and constructive
- Help others when possible
- Follow the contribution guidelines
- No spam or self-promotion

---

## Support

### Getting Help

**For help and support:**

1. **Read this wiki** - Most questions are answered here
2. **Check FAQ section** - Common issues and solutions
3. **Search existing issues** on GitHub
4. **Create a new issue** if your problem isn't covered

### Issue Tracker

Report bugs and request features on GitHub:  
[https://github.com/MathsAnalysis/VirtualShulker/issues](https://github.com/MathsAnalysis/VirtualShulker/issues)

### Community

- **GitHub Discussions:** Ask questions and share configurations
- **Issue Tracker:** Report bugs and request features
- **Pull Requests:** Contribute code and improvements

### Commercial Support

For commercial support, server setup assistance, or custom modifications, contact the author via GitHub.

---

## Additional Resources

### Links

- **GitHub Repository:** [https://github.com/MathsAnalysis/VirtualShulker](https://github.com/MathsAnalysis/VirtualShulker)
- **Issue Tracker:** [https://github.com/MathsAnalysis/VirtualShulker/issues](https://github.com/MathsAnalysis/VirtualShulker/issues)
- **Latest Release:** [https://github.com/MathsAnalysis/VirtualShulker/releases/latest](https://github.com/MathsAnalysis/VirtualShulker/releases/latest)

### Related Documentation

- [[MiniMessage Format](https://docs.advntr.dev/minimessage/format.html)](https://docs.advntr.dev/minimessage/format.html)
- [[Paper API Documentation](https://papermc.io/javadocs)](https://papermc.io/javadocs)
- [[Spigot API Reference](https://hub.spigotmc.org/javadocs/spigot/)](https://hub.spigotmc.org/javadocs/spigot/)

---

**Thank you for using VirtualShulker!**

*Last updated: December 2024*