<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="PIDON coding language">PIDON coding language</h1>
<p><em>A comprehensive reference covering the PIDON language, its addon runtime model, the Pidon Virtual Machine (PVM), the <code>.pbc</code> bytecode deployment pipeline, the SharkTank extension module, and complete system requirements.</em></p>
<hr>
<h2 data-heading="Table of Contents">Table of Contents</h2>
<ul>
<li><a href="#1-introduction-and-design-philosophy" data-href="#1-introduction-and-design-philosophy" class="internal-link">1. Introduction and Design Philosophy</a>
<ul>
<li><a href="#11-the-anchor-architecture" data-href="#11-the-anchor-architecture" class="internal-link">1.1 The Anchor Architecture</a></li>
<li><a href="#12-design-goals" data-href="#12-design-goals" class="internal-link">1.2 Design Goals</a></li>
<li><a href="#13-the-principle-of-alternative-paths" data-href="#13-the-principle-of-alternative-paths" class="internal-link">1.3 The Principle of Alternative Paths</a></li>
</ul>
</li>
<li><a href="#2-basic-syntax-and-variables" data-href="#2-basic-syntax-and-variables" class="internal-link">2. Basic Syntax and Variables</a>
<ul>
<li><a href="#21-variable-declaration-and-the-curly-brace-rule" data-href="#21-variable-declaration-and-the-curly-brace-rule" class="internal-link">2.1 Variable Declaration and the Curly-Brace Rule</a></li>
<li><a href="#22-standard-output-type" data-href="#22-standard-output-type" class="internal-link">2.2 Standard Output: <code>type()</code></a></li>
<li><a href="#23-the-s-string-syntax" data-href="#23-the-s-string-syntax" class="internal-link">2.3 The <code>s"..."</code> String Syntax</a></li>
<li><a href="#24-functions-and-execution-control-define-and-stop" data-href="#24-functions-and-execution-control-define-and-stop" class="internal-link">2.4 Functions and Execution Control: <code>Define</code> and <code>stop</code></a></li>
<li><a href="#25-mathematics" data-href="#25-mathematics" class="internal-link">2.5 Mathematics</a></li>
<li><a href="#26-file-content-syntax-the-f-prefix" data-href="#26-file-content-syntax-the-f-prefix" class="internal-link">2.6 File-Content Syntax: the <code>f""</code> Prefix</a></li>
<li><a href="#27-space-to-underscore-processing" data-href="#27-space-to-underscore-processing" class="internal-link">2.7 Space-to-Underscore Processing</a></li>
</ul>
</li>
<li><a href="#3-data-management-databases-local-storage-and-file-io" data-href="#3-data-management-databases-local-storage-and-file-io" class="internal-link">3. Data Management: Databases, Local Storage, and File I/O</a>
<ul>
<li><a href="#31-databases-db-versus-local-storage-ls" data-href="#31-databases-db-versus-local-storage-ls" class="internal-link">3.1 Databases (<code>db</code>) versus Local Storage (<code>ls</code>)</a></li>
<li><a href="#32-database-manipulation" data-href="#32-database-manipulation" class="internal-link">3.2 Database Manipulation</a></li>
<li><a href="#33-file-operations" data-href="#33-file-operations" class="internal-link">3.3 File Operations</a></li>
<li><a href="#34-path-execution-from---run" data-href="#34-path-execution-from---run" class="internal-link">3.4 Path Execution: <code>From ... &#x26;&#x26; Run</code></a></li>
<li><a href="#35-environment-and-configuration-loading" data-href="#35-environment-and-configuration-loading" class="internal-link">3.5 Environment and Configuration Loading</a></li>
</ul>
</li>
<li><a href="#4-control-flow-loops-and-conditionals" data-href="#4-control-flow-loops-and-conditionals" class="internal-link">4. Control Flow: Loops and Conditionals</a>
<ul>
<li><a href="#41-conditional-logic" data-href="#41-conditional-logic" class="internal-link">4.1 Conditional Logic</a></li>
<li><a href="#42-loops" data-href="#42-loops" class="internal-link">4.2 Loops</a></li>
<li><a href="#43-loop-iteration-counter-loop" data-href="#43-loop-iteration-counter-loop" class="internal-link">4.3 Loop Iteration Counter: <code>/loop/</code></a></li>
</ul>
</li>
<li><a href="#5-advanced-features" data-href="#5-advanced-features" class="internal-link">5. Advanced Features</a>
<ul>
<li><a href="#51-user-interaction" data-href="#51-user-interaction" class="internal-link">5.1 User Interaction</a></li>
<li><a href="#52-web-fetching-and-source-grabbing" data-href="#52-web-fetching-and-source-grabbing" class="internal-link">5.2 Web Fetching and Source Grabbing</a></li>
<li><a href="#53-meta-programming" data-href="#53-meta-programming" class="internal-link">5.3 Meta-Programming</a></li>
<li><a href="#54-cross-platform-file-execution" data-href="#54-cross-platform-file-execution" class="internal-link">5.4 Cross-Platform File Execution</a></li>
</ul>
</li>
<li><a href="#6-the-addon-and-wrapper-system" data-href="#6-the-addon-and-wrapper-system" class="internal-link">6. The Addon and Wrapper System</a>
<ul>
<li><a href="#61-importing-runtimes" data-href="#61-importing-runtimes" class="internal-link">6.1 Importing Runtimes</a></li>
<li><a href="#62-wrapper-syntax" data-href="#62-wrapper-syntax" class="internal-link">6.2 Wrapper Syntax</a></li>
<li><a href="#63-the-wrapper-spacing-rule" data-href="#63-the-wrapper-spacing-rule" class="internal-link">6.3 The Wrapper Spacing Rule</a></li>
<li><a href="#64-variable-injection-across-runtimes" data-href="#64-variable-injection-across-runtimes" class="internal-link">6.4 Variable Injection Across Runtimes</a></li>
<li><a href="#65-language-specific-feature-notes" data-href="#65-language-specific-feature-notes" class="internal-link">6.5 Language-Specific Feature Notes</a></li>
<li><a href="#66-the-pidon-wrapper-pidon" data-href="#66-the-pidon-wrapper-pidon" class="internal-link">6.6 The Pidon Wrapper: <code>pidon"""..."""</code></a></li>
<li><a href="#67-multi-language-integration" data-href="#67-multi-language-integration" class="internal-link">6.7 Multi-Language Integration</a></li>
</ul>
</li>
<li><a href="#7-error-handling-and-troubleshooting" data-href="#7-error-handling-and-troubleshooting" class="internal-link">7. Error Handling and Troubleshooting</a>
<ul>
<li><a href="#71-silent-auto-correction-engine" data-href="#71-silent-auto-correction-engine" class="internal-link">7.1 Silent Auto-Correction Engine</a></li>
<li><a href="#72-error-control-variables" data-href="#72-error-control-variables" class="internal-link">7.2 Error-Control Variables</a></li>
<li><a href="#73-troubleshooting-reference" data-href="#73-troubleshooting-reference" class="internal-link">7.3 Troubleshooting Reference</a></li>
<li><a href="#74-best-practices-for-production-scripts" data-href="#74-best-practices-for-production-scripts" class="internal-link">7.4 Best Practices for Production Scripts</a></li>
<li><a href="#75-frequently-asked-questions" data-href="#75-frequently-asked-questions" class="internal-link">7.5 Frequently Asked Questions</a></li>
</ul>
</li>
<li><a href="#8-sharktank-extension" data-href="#8-sharktank-extension" class="internal-link">8. SharkTank Extension</a>
<ul>
<li><a href="#81-overview-and-import" data-href="#81-overview-and-import" class="internal-link">8.1 Overview and Import</a></li>
<li><a href="#82-range-loops" data-href="#82-range-loops" class="internal-link">8.2 Range Loops</a></li>
<li><a href="#83-lists-and-data-access" data-href="#83-lists-and-data-access" class="internal-link">8.3 Lists and Data Access</a></li>
<li><a href="#84-input-storage" data-href="#84-input-storage" class="internal-link">8.4 Input Storage</a></li>
<li><a href="#85-containers" data-href="#85-containers" class="internal-link">8.5 Containers</a></li>
<li><a href="#86-error-handling-extended" data-href="#86-error-handling-extended" class="internal-link">8.6 Error Handling (Extended)</a></li>
<li><a href="#87-command-execution" data-href="#87-command-execution" class="internal-link">8.7 Command Execution</a></li>
<li><a href="#88-time-function" data-href="#88-time-function" class="internal-link">8.8 Time Function</a></li>
<li><a href="#89-persistent-storage-store" data-href="#89-persistent-storage-store" class="internal-link">8.9 Persistent Storage (<code>store{}</code>)</a></li>
<li><a href="#810-input-monitoring-keylogger" data-href="#810-input-monitoring-keylogger" class="internal-link">8.10 Input Monitoring (Keylogger)</a></li>
<li><a href="#811-routes" data-href="#811-routes" class="internal-link">8.11 Routes</a></li>
<li><a href="#812-cache" data-href="#812-cache" class="internal-link">8.12 Cache</a></li>
<li><a href="#813-spin-function" data-href="#813-spin-function" class="internal-link">8.13 Spin Function</a></li>
<li><a href="#814-bundled-addon-imports-complete-documentation" data-href="#814-bundled-addon-imports-complete-documentation" class="internal-link">8.14 Bundled Addon Imports (Complete Documentation)</a></li>
<li><a href="#815-configuring-sharktank-imports" data-href="#815-configuring-sharktank-imports" class="internal-link">8.15 Configuring SharkTank Imports</a></li>
</ul>
</li>
<li><a href="#9-the-cli-surface-and-pvm-overview" data-href="#9-the-cli-surface-and-pvm-overview" class="internal-link">9. The CLI Surface and PVM Overview</a>
<ul>
<li><a href="#91-deployment-flow" data-href="#91-deployment-flow" class="internal-link">9.1 Deployment Flow</a></li>
<li><a href="#92-development-mode" data-href="#92-development-mode" class="internal-link">9.2 Development Mode</a></li>
<li><a href="#93-direct-addon-execution" data-href="#93-direct-addon-execution" class="internal-link">9.3 Direct Addon Execution</a></li>
<li><a href="#94-building-and-running-pbc-artifacts" data-href="#94-building-and-running-pbc-artifacts" class="internal-link">9.4 Building and Running <code>.pbc</code> Artifacts</a></li>
<li><a href="#95-bytecode-inspection-and-debugging" data-href="#95-bytecode-inspection-and-debugging" class="internal-link">9.5 Bytecode Inspection and Debugging</a></li>
<li><a href="#96-pvm-management" data-href="#96-pvm-management" class="internal-link">9.6 PVM Management</a></li>
<li><a href="#97-database-and-local-storage-cli" data-href="#97-database-and-local-storage-cli" class="internal-link">9.7 Database and Local Storage CLI</a></li>
</ul>
</li>
<li><a href="#10-bytecode-and-deployment" data-href="#10-bytecode-and-deployment" class="internal-link">10. Bytecode and Deployment</a>
<ul>
<li><a href="#101-the-pbc-format" data-href="#101-the-pbc-format" class="internal-link">10.1 The <code>.pbc</code> Format</a></li>
<li><a href="#102-compilation-pipeline" data-href="#102-compilation-pipeline" class="internal-link">10.2 Compilation Pipeline</a></li>
<li><a href="#103-build-time-flags" data-href="#103-build-time-flags" class="internal-link">10.3 Build-Time Flags</a></li>
<li><a href="#104-inspecting-compiled-bytecode" data-href="#104-inspecting-compiled-bytecode" class="internal-link">10.4 Inspecting Compiled Bytecode</a></li>
<li><a href="#105-interactive-bytecode-debugging" data-href="#105-interactive-bytecode-debugging" class="internal-link">10.5 Interactive Bytecode Debugging</a></li>
<li><a href="#106-executing-pbc-with-runtime-overrides" data-href="#106-executing-pbc-with-runtime-overrides" class="internal-link">10.6 Executing <code>.pbc</code> with Runtime Overrides</a></li>
<li><a href="#107-cross-platform-deployment-patterns" data-href="#107-cross-platform-deployment-patterns" class="internal-link">10.7 Cross-Platform Deployment Patterns</a></li>
<li><a href="#108-bundled-resources-and-unpack" data-href="#108-bundled-resources-and-unpack" class="internal-link">10.8 Bundled Resources and Unpack</a></li>
<li><a href="#109-pvm-lifecycle-and-operations" data-href="#109-pvm-lifecycle-and-operations" class="internal-link">10.9 PVM Lifecycle and Operations</a></li>
</ul>
</li>
<li><a href="#11-system-requirements-and-hardware-specifications" data-href="#11-system-requirements-and-hardware-specifications" class="internal-link">11. System Requirements and Hardware Specifications</a>
<ul>
<li><a href="#111-minimum-requirements" data-href="#111-minimum-requirements" class="internal-link">11.1 Minimum Requirements</a></li>
<li><a href="#112-recommended-requirements" data-href="#112-recommended-requirements" class="internal-link">11.2 Recommended Requirements</a></li>
<li><a href="#113-per-addon-resource-requirements" data-href="#113-per-addon-resource-requirements" class="internal-link">11.3 Per-Addon Resource Requirements</a></li>
<li><a href="#114-supported-operating-systems" data-href="#114-supported-operating-systems" class="internal-link">11.4 Supported Operating Systems</a></li>
</ul>
</li>
<li><a href="#12-learning-tips-and-tricks" data-href="#12-learning-tips-and-tricks" class="internal-link">12. Learning Tips and Tricks</a></li>
<li><a href="#13-consolidated-reference-examples" data-href="#13-consolidated-reference-examples" class="internal-link">13. Consolidated Reference Examples</a></li>
<li><a href="#14-operational-runbook-summary" data-href="#14-operational-runbook-summary" class="internal-link">14. Operational Runbook Summary</a></li>
<li><a href="#15-security-best-practices-and-compliance" data-href="#15-security-best-practices-and-compliance" class="internal-link">15. Security Best Practices and Compliance</a>
<ul>
<li><a href="#151-handling-sensitive-data" data-href="#151-handling-sensitive-data" class="internal-link">15.1 Handling Sensitive Data</a></li>
<li><a href="#152-using---obfuscate-and---minify" data-href="#152-using---obfuscate-and---minify" class="internal-link">15.2 Using <code>--obfuscate</code> and <code>--minify</code></a></li>
<li><a href="#153-keylogger-legal-and-ethical-considerations" data-href="#153-keylogger-legal-and-ethical-considerations" class="internal-link">15.3 Keylogger Legal and Ethical Considerations</a></li>
<li><a href="#154-secure-deployment-checklist" data-href="#154-secure-deployment-checklist" class="internal-link">15.4 Secure Deployment Checklist</a></li>
</ul>
</li>
<li><a href="#16-performance-optimization-and-profiling" data-href="#16-performance-optimization-and-profiling" class="internal-link">16. Performance Optimization and Profiling</a>
<ul>
<li><a href="#161-lazy-loading-and-selective-imports" data-href="#161-lazy-loading-and-selective-imports" class="internal-link">16.1 Lazy Loading and Selective Imports</a></li>
<li><a href="#162-profiling-scripts" data-href="#162-profiling-scripts" class="internal-link">16.2 Profiling Scripts</a></li>
<li><a href="#163-memory-management-with-multiple-runtimes" data-href="#163-memory-management-with-multiple-runtimes" class="internal-link">16.3 Memory Management with Multiple Runtimes</a></li>
<li><a href="#164-reducing-startup-time" data-href="#164-reducing-startup-time" class="internal-link">16.4 Reducing Startup Time</a></li>
</ul>
</li>
<li><a href="#17-advanced-debugging-and-diagnostics" data-href="#17-advanced-debugging-and-diagnostics" class="internal-link">17. Advanced Debugging and Diagnostics</a>
<ul>
<li><a href="#171-combining-pidon-inspect-pidon-debug-and-verbose-mode" data-href="#171-combining-pidon-inspect-pidon-debug-and-verbose-mode" class="internal-link">17.1 Combining <code>pidon inspect</code>, <code>pidon debug</code>, and Verbose Mode</a></li>
<li><a href="#172-interpreting-error-logs" data-href="#172-interpreting-error-logs" class="internal-link">17.2 Interpreting Error Logs</a></li>
<li><a href="#173-using---catch-all-and-error-logging" data-href="#173-using---catch-all-and-error-logging" class="internal-link">17.3 Using <code>--catch-all</code> and Error Logging</a></li>
<li><a href="#174-remote-debugging-via-web-socket" data-href="#174-remote-debugging-via-web-socket" class="internal-link">17.4 Remote Debugging via Web Socket</a></li>
</ul>
</li>
<li><a href="#18-integration-patterns-and-enterprise-use-cases" data-href="#18-integration-patterns-and-enterprise-use-cases" class="internal-link">18. Integration Patterns and Enterprise Use Cases</a>
<ul>
<li><a href="#181-cicd-pipelines" data-href="#181-cicd-pipelines" class="internal-link">18.1 CI/CD Pipelines</a></li>
<li><a href="#182-microservices-orchestration" data-href="#182-microservices-orchestration" class="internal-link">18.2 Microservices Orchestration</a></li>
<li><a href="#183-data-processing-and-etl" data-href="#183-data-processing-and-etl" class="internal-link">18.3 Data Processing and ETL</a></li>
<li><a href="#184-cross-language-automation" data-href="#184-cross-language-automation" class="internal-link">18.4 Cross-Language Automation</a></li>
</ul>
</li>
<li><a href="#19-troubleshooting-common-runtime-and-deployment-issues" data-href="#19-troubleshooting-common-runtime-and-deployment-issues" class="internal-link">19. Troubleshooting Common Runtime and Deployment Issues</a>
<ul>
<li><a href="#191-runtime-missing-or-version-mismatch" data-href="#191-runtime-missing-or-version-mismatch" class="internal-link">19.1 Runtime Missing or Version Mismatch</a></li>
<li><a href="#192-bytecode-compatibility" data-href="#192-bytecode-compatibility" class="internal-link">19.2 Bytecode Compatibility</a></li>
<li><a href="#193-environment-variable-resolution" data-href="#193-environment-variable-resolution" class="internal-link">19.3 Environment Variable Resolution</a></li>
<li><a href="#194-file-and-directory-permissions" data-href="#194-file-and-directory-permissions" class="internal-link">19.4 File and Directory Permissions</a></li>
<li><a href="#195-network-and-firewall-issues" data-href="#195-network-and-firewall-issues" class="internal-link">19.5 Network and Firewall Issues</a></li>
</ul>
</li>
</ul>
<hr>
<h2 data-heading="1. Introduction and Design Philosophy">1. Introduction and Design Philosophy</h2>
<p>PIDON is a lightweight, multi-paradigm scripting language engineered to act as a universal orchestrator—referred to internally as an <strong>Anchor</strong>—for embedded language runtimes. By unifying the ergonomic strengths of Python, Go, Lua, Rust, JavaScript, TypeScript, React, and C under a single top-level syntax, PIDON allows developers to author one script that seamlessly delegates code blocks to multiple language engines without forcing the author to switch files, toolchains, or execution contexts.</p>
<p>The execution model is built around the <strong>PIDON Virtual Machine (PVM)</strong>. Human-readable <code>.pidon</code> source files are compiled into portable Pidon Bytecode (<code>.pbc</code>), which the PVM interprets across Windows, Linux, macOS, BSD, Docker, and cloud environments. This separation between source and bytecode enables a strict "write once, run anywhere" deployment pipeline: developers distribute <code>.pbc</code> artifacts, and the PVM running on the target platform resolves runtime-specific concerns such as addon availability, file paths, and environment variables.</p>
<h3 data-heading="1.1 The Anchor Architecture">1.1 The Anchor Architecture</h3>
<p>The Anchor system is the architectural core of PIDON. Rather than reimplementing a competing runtime for every problem domain, PIDON functions as a dispatcher. When the parser encounters a language wrapper (e.g., <code>python"""..."""</code>, <code>lua"""..."""</code>, <code>rust"""..."""</code>, <code>golang"""..."""</code>, <code>javascript"""..."""</code>, <code>typescript"""..."""</code>, <code>c"""..."""</code>, or <code>react"""..."""</code>), it isolates the inner content as raw plain text, identifies the active addon runtime via the prior <code>import</code> declaration, and hands the block off to that runtime for execution. The result is then re-injected into PIDON's shared variable scope, allowing subsequent PIDON logic—and subsequent addon blocks in different languages—to consume it.</p>
<blockquote>
<p><strong>Architectural Note — Lazy Runtime Loading</strong><br>
Addon runtimes are not loaded at process start. The PVM defers loading a runtime until the parser encounters the first wrapper for that language. This keeps small scripts fast and avoids the memory cost of, for example, instantiating a Rust toolchain when a script only ever uses embedded Python.</p>
</blockquote>
<h3 data-heading="1.2 Design Goals">1.2 Design Goals</h3>
<ul>
<li>Compile once into portable <code>.pbc</code> bytecode that runs on any PVM-equipped host.</li>
<li>Automatically load imported language runtimes only when the corresponding wrapper is first encountered.</li>
<li>Execute PIDON's native commands while delegating wrapped code to any supported language without escape-character friction.</li>
<li>Maintain a lightweight, fast, and platform-independent runtime footprint.</li>
<li>Provide a single, unified variable scope that crosses language boundaries through plain-text injection.</li>
<li>Support optional module bundling so developers can include only the runtimes they need.</li>
</ul>
<h3 data-heading="1.3 The Principle of Alternative Paths">1.3 The Principle of Alternative Paths</h3>
<p>A defining characteristic of PIDON is that <strong>there is almost always more than one way to accomplish a given task</strong>. Throughout this specification, primary solutions are accompanied by their alternatives so that developers can select the approach best suited to their use case. Examples include:</p>
<ul>
<li><strong>Storage</strong>: choosing <code>db</code> (persistent database file) versus <code>ls</code> (volatile local storage) versus <code>store{}</code> (SharkTank JSON persistence) for state retention.</li>
<li><strong>File generation</strong>: choosing <code>let db ... = f"..."</code> (database with embedded content) versus <code>Make ...; Content: f"..."</code> (physical text file).</li>
<li><strong>Addons</strong>: choosing inline single-line wrappers (<code>python"""print('hi')"""</code>) versus multi-line wrapped blocks for longer code.</li>
<li><strong>Loops</strong>: choosing a standard <code>while</code> or <code>for</code> construct versus the <code>repeat N of x</code> syntax versus SharkTank's <code>to{}</code> range loop for counted iterations.</li>
<li><strong>Output</strong>: choosing <code>type("...")</code> for plain interpolated strings versus <code>type(s"...")</code> for raw math, Python evaluations, or direct concatenations.</li>
</ul>
<p>When two paths exist, this document explicitly contrasts them and explains the trade-offs.</p>
<hr>
<h2 data-heading="2. Basic Syntax and Variables">2. Basic Syntax and Variables</h2>
<h3 data-heading="2.1 Variable Declaration and the Curly-Brace Rule">2.1 Variable Declaration and the Curly-Brace Rule</h3>
<p>Every variable in PIDON—whether being declared, assigned, or referenced—must be wrapped in curly braces. This is the single most important syntactic rule in the language and applies universally across assignments, function calls, conditionals, loops, and injections into addon wrappers.</p>
<pre><code class="language-pidon">{variable_name} = "value"
type({variable_name})
</code></pre>
<blockquote>
<p><strong>Warning — Forgetting the Curly Braces</strong><br>
A statement such as <code>type(variable_name)</code> (without braces) will not resolve the variable. The PIDON pre-processor only recognizes <code>{...}</code> as a variable token; bare identifiers are treated as literal text and will produce unexpected output or silent auto-correction (see §7).</p>
</blockquote>
<blockquote>
<p><strong>Critical Rule — Quotes vs. Curly Braces</strong><br>
<code>"text"</code> is always a literal string. <code>{variable}</code> is always a variable reference. This rule applies universally across every PIDON feature, including <code>type()</code>, <code>store{}</code>, <code>cache.item()</code>, <code>command()</code>, and all addon wrappers. Never confuse the two.</p>
</blockquote>
<h3 data-heading="2.2 Standard Output: &#x60;type()&#x60;">2.2 Standard Output: <code>type()</code></h3>
<p>The <code>type()</code> function is PIDON's primary console-output mechanism. It is functionally equivalent to Python's <code>print()</code>, accepting either a literal string or a <code>{variable}</code> reference. Inside a <code>type("...")</code> call, PIDON performs standard variable interpolation: any <code>{variable}</code> token inside the quoted string is resolved to its current value before output.</p>
<pre><code class="language-pidon">{name} = "Alice"
type("Hello, {name}")
</code></pre>
<h3 data-heading="2.3 The &#x60;s&#x22;...&#x22;&#x60; String Syntax">2.3 The <code>s"..."</code> String Syntax</h3>
<p>PIDON provides a secondary string form, <code>s"..."</code>, for cases where the string must carry <strong>raw math operations, Python-style evaluations, or direct concatenations</strong> that should be evaluated rather than treated as plain text. The <code>s</code> prefix signals to the engine that the enclosed content is a computed expression rather than a literal.</p>
<p>The canonical structural example is:</p>
<pre><code class="language-pidon">type(s"the final result is " {number one} + {number 2} ".)")
</code></pre>
<p>In this form, the engine concatenates the literal prefix <code>"the final result is "</code>, evaluates the math operation <code>{number one} + {number 2}</code>, and appends the literal suffix <code>".)"</code>.</p>
<blockquote>
<p><strong>Critical Drawback — No Variable Interpolation Inside <code>s"..."</code></strong><br>
Unlike standard <code>type("...")</code> strings, <strong>any PIDON variable wrapped in <code>{}</code> inside an <code>s"..."</code> string will not be parsed</strong> and will instead be emitted as raw literal brackets. For example:</p>
<pre><code class="language-pidon">{username} = "john"
type(s"hello {username}")
</code></pre>
<p>This outputs exactly <code>hello {username}</code>, <strong>not</strong> <code>hello john</code>. To inject variables into an <code>s"..."</code> string, they must participate in the evaluated expression itself (e.g., <code>s"hello " + {username}</code>), not appear as bracket tokens inside the quoted portion.</p>
</blockquote>
<h3 data-heading="2.4 Functions and Execution Control: &#x60;Define&#x60; and &#x60;stop&#x60;">2.4 Functions and Execution Control: <code>Define</code> and <code>stop</code></h3>
<ul>
<li><code>Define {function_name}</code> creates a named function, analogous to Python's <code>def</code>. All lines following a <code>Define</code> declaration are considered part of the function body.</li>
<li><code>stop</code> halts the current execution scope. When used inside a <code>Define</code> block, it terminates the function. When used at the top level, it ends the script.</li>
</ul>
<blockquote>
<p><strong>Warning — Missing <code>stop</code> After <code>Define</code></strong><br>
Every <code>Define</code> block <strong>must</strong> be terminated with <code>stop</code>. Without it, the parser will treat every subsequent line in the file—including unrelated top-level code—as part of the function body. This is one of the most common silent-failure modes in PIDON. If a script appears to do nothing when run, check that every <code>Define</code> is paired with a <code>stop</code>.</p>
</blockquote>
<pre><code class="language-pidon">Define greet_user
    type("Welcome back.")
stop

type("Script continues here after the function.")
stop
</code></pre>
<h3 data-heading="2.5 Mathematics">2.5 Mathematics</h3>
<p>Mathematical operators behave identically to Python's, including standard precedence (multiplication and division bind tighter than addition and subtraction). Spacing around operators is recommended for readability and processing efficiency but is not strictly required.</p>

Operator | Meaning
-- | --
+ | Addition
- | Subtraction
x or * | Multiplication
/ | Division


<hr>
<h2 data-heading="15. Security Best Practices and Compliance">15. Security Best Practices and Compliance</h2>
<p>Security is a critical consideration when developing and deploying PIDON scripts, especially those that handle sensitive data, execute external commands, or use input monitoring features. This section provides guidelines to ensure your PIDON deployments are secure and compliant with relevant regulations.</p>
<h3 data-heading="15.1 Handling Sensitive Data">15.1 Handling Sensitive Data</h3>
<p>PIDON scripts often manage configuration secrets, API keys, and user data. Follow these principles to protect sensitive information:</p>
<ul>
<li><strong>Never hardcode secrets</strong> in source code. Use environment variables or load them from secure configuration files (e.g., via <code>load env()</code>).</li>
<li><strong>Use <code>--obfuscate</code></strong> for production builds to make reverse-engineering more difficult, but remember that obfuscation is not encryption.</li>
<li><strong>Avoid logging sensitive data</strong> in production. Use <code>{verbose}</code> and <code>{debug}</code> only during development; disable them in production builds.</li>
<li><strong>For database storage (<code>db</code>, <code>ls</code>, <code>store{}</code>)</strong>, consider encrypting values before storage if they contain personally identifiable information (PII) or trade secrets. PIDON does not provide built-in encryption; you can use an addon (e.g., Python's <code>cryptography</code>) to encrypt/decrypt data within wrappers.</li>
</ul>
<p><strong>Example: Using environment variables for secrets</strong></p>
<pre><code class="language-pidon">load env(secrets.env)   // secrets.env contains API_KEY=...
{key} = "API_KEY"       // Variable contains the value from environment
type("API key loaded securely.")
</code></pre>
<h3 data-heading="15.2 Using &#x60;--obfuscate&#x60; and &#x60;--minify&#x60;">15.2 Using <code>--obfuscate</code> and <code>--minify</code></h3>
<ul>
<li><strong>Always use <code>--obfuscate --minify</code> for public or partner distributions.</strong> This reduces the risk of intellectual property theft and makes it harder to modify the bytecode maliciously.</li>
<li><strong>Keep the original source</strong> in a secure version control system; do not rely on the obfuscated bytecode as the sole record of your logic.</li>
<li><strong>Combine with runtime integrity checks</strong> if possible (e.g., verify checksums of <code>.pbc</code> files at startup) to detect tampering.</li>
</ul>
<h3 data-heading="15.3 Keylogger Legal and Ethical Considerations">15.3 Keylogger Legal and Ethical Considerations</h3>
<p>The keylogger feature (<code>import keylogger</code>) is a powerful capability that must be used responsibly.</p>
<ul>
<li><strong>Obtain explicit, informed consent</strong> from any user whose keystrokes will be monitored. This is not just a best practice; it is a legal requirement in many jurisdictions.</li>
<li><strong>Provide clear notice</strong> of what data is being collected, how long it will be stored, and who will have access.</li>
<li><strong>Limit collection scope</strong> to the minimum necessary for your legitimate purpose. Use <code>monitor_read(word"")</code> (word boundaries) instead of <code>monitor_read(letter"")</code> whenever possible to reduce data capture.</li>
<li><strong>Store captured data securely</strong> (e.g., in an encrypted <code>store{}</code> or database) and implement a retention policy.</li>
<li><strong>Never use the keylogger for malicious purposes</strong> such as stealing passwords, credit card numbers, or other sensitive information without explicit authorization.</li>
</ul>
<p>PIDON's security prompt (press 1 to confirm) is a safeguard, but it is not a substitute for proper legal and ethical practices. Always consult with legal counsel before deploying keylogger functionality.</p>
<h3 data-heading="15.4 Secure Deployment Checklist">15.4 Secure Deployment Checklist</h3>
<ul class="contains-task-list">
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox"><strong>Source code</strong> – stored in version control, no secrets hardcoded.</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox"><strong>Build</strong> – use <code>--obfuscate --minify</code> for production.</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox"><strong>Environment</strong> – preload secrets via <code>pidon env load</code> or <code>load env()</code>.</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox"><strong>Runtimes</strong> – ensure only necessary runtimes are installed; disable unused ones.</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox"><strong>Permissions</strong> – run PVM with the least privilege necessary (avoid root/admin).</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox"><strong>Network</strong> – if using web fetching, validate URLs and sanitize inputs to prevent injection.</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox"><strong>Logging</strong> – disable verbose and debug logs in production; use <code>--catch-all</code> only for error auditing if needed.</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox"><strong>Monitoring</strong> – if using keylogger, implement audit trails and consent mechanisms.</li>
</ul>
<hr>
<h2 data-heading="16. Performance Optimization and Profiling">16. Performance Optimization and Profiling</h2>
<p>While PIDON is lightweight, performance can degrade when running large scripts, using multiple addon runtimes, or performing heavy I/O. This section offers optimization strategies.</p>
<h3 data-heading="16.1 Lazy Loading and Selective Imports">16.1 Lazy Loading and Selective Imports</h3>
<ul>
<li><strong>Use <code>import SharkTank.core</code></strong> if you don't need JavaScript, TypeScript, C, or React. This reduces memory and startup time.</li>
<li><strong>Import runtimes only when needed</strong> – the PVM loads them lazily, but the <code>import</code> statement still reserves resources. For example, if you only use Python, do not import Lua.</li>
<li><strong>Combine selective imports</strong> to tailor the environment to your script's exact needs.</li>
</ul>
<h3 data-heading="16.2 Profiling Scripts">16.2 Profiling Scripts</h3>
<p>PIDON provides built-in tools to measure performance:</p>
<ul>
<li><strong>Use <code>time()</code></strong> to record timestamps before and after critical sections, and calculate elapsed time.</li>
<li><strong>Enable verbose mode</strong> (<code>{verbose} = /verbose output/</code> or <code>pidon dev --verbose</code>) to see operation durations.</li>
<li><strong>For addon code</strong>, embed timing logic inside the wrapper (e.g., Python's <code>time</code> module).</li>
</ul>
<p><strong>Example: Measuring loop performance</strong></p>
<pre><code class="language-pidon">{start} = time()
to{
    1-10000
}
{end} = time()
type("Loop took: {end} - {start}")
</code></pre>
<h3 data-heading="16.3 Memory Management with Multiple Runtimes">16.3 Memory Management with Multiple Runtimes</h3>
<ul>
<li><strong>Each loaded runtime consumes memory</strong> (see §11.3). Use selective imports to minimize footprint.</li>
<li><strong>When using <code>store{}</code></strong>, avoid storing extremely large JSON blobs; consider using <code>db</code> or <code>ls</code> with file streaming.</li>
<li><strong>Cache frequently accessed files</strong> with <code>cache.item()</code> to reduce disk I/O, but be mindful of cache size; it is cleared on script exit.</li>
<li><strong>Use <code>spin()</code> sparingly</strong> for short bursts; for long-running loops, prefer <code>to{}</code> or <code>repeat</code> with a delay if needed (though PIDON does not have a built-in sleep; you can use addon code).</li>
</ul>
<h3 data-heading="16.4 Reducing Startup Time">16.4 Reducing Startup Time</h3>
<ul>
<li><strong>Build with <code>--minify</code></strong> to reduce bytecode size and parsing overhead.</li>
<li><strong>Preload environment</strong> with <code>pidon env load</code> to avoid runtime file reads.</li>
<li><strong>If using addons</strong>, ensure they are installed and up-to-date; stale runtimes may cause startup delays due to dependency checks.</li>
<li><strong>For rapid iteration</strong>, use <code>pidon dev</code> with <code>--raw</code> and <code>--verbose</code> to catch errors early, but for final deployment, build a single <code>.pbc</code>.</li>
</ul>
<hr>
<h2 data-heading="17. Advanced Debugging and Diagnostics">17. Advanced Debugging and Diagnostics</h2>
<p>Effective debugging is essential for complex PIDON applications. This section describes advanced techniques to diagnose issues quickly.</p>
<h3 data-heading="17.1 Combining &#x60;pidon inspect&#x60;, &#x60;pidon debug&#x60;, and Verbose Mode">17.1 Combining <code>pidon inspect</code>, <code>pidon debug</code>, and Verbose Mode</h3>
<ol>
<li><strong>Inspect the bytecode</strong> to verify the instruction stream and symbol table:
<pre><code class="language-bash">pideon inspect app.pbc
</code></pre>
</li>
<li><strong>Run with verbose mode</strong> to observe execution in detail:
<pre><code class="language-bash">pideon dev --verbose app.pidon
</code></pre>
</li>
<li><strong>If the issue persists</strong>, debug the compiled <code>.pbc</code> step by step:
<pre><code class="language-bash">pideon debug app.pbc
</code></pre>
Press Enter to advance; watch variables and flow.</li>
</ol>
<h3 data-heading="17.2 Interpreting Error Logs">17.2 Interpreting Error Logs</h3>
<ul>
<li>The <code>{debug} = (/fetch --{N} commands/)</code> variable retrieves the last <code>N</code> executed commands. Use this to reconstruct the path to failure.</li>
<li><code>fetch {error} = type("/last_error/")</code> captures the most recent error message.</li>
<li>In verbose mode, orange text indicates auto-corrections; this can help identify subtle syntax issues.</li>
</ul>
<h3 data-heading="17.3 Using &#x60;--catch-all&#x60; and Error Logging">17.3 Using <code>--catch-all</code> and Error Logging</h3>
<ul>
<li><code>pidon dev --catch-all app.pidon</code> writes all errors (including auto-corrections) to <code>error.log</code> in the working directory, suppressing terminal output. This is useful for debugging in headless environments.</li>
<li>Combine with <code>{dont fix}</code> to see raw errors rather than auto-corrected ones.</li>
</ul>
<h3 data-heading="17.4 Remote Debugging via Web Socket">17.4 Remote Debugging via Web Socket</h3>
<ul>
<li><code>pidon dev --port 8080 app.pidon</code> opens a WebSocket server on port 8080. Connect a browser to <code>http://localhost:8080</code> to view live logs and interact with the PVM.</li>
<li>This is especially useful for debugging scripts that run on remote servers or inside containers.</li>
</ul>
<hr>
<h2 data-heading="18. Integration Patterns and Enterprise Use Cases">18. Integration Patterns and Enterprise Use Cases</h2>
<p>PIDON's polyglot capabilities and lightweight footprint make it suitable for a variety of enterprise scenarios.</p>
<h3 data-heading="18.1 CI/CD Pipelines">18.1 CI/CD Pipelines</h3>
<ul>
<li><strong>Use PIDON as a build orchestration layer</strong> – combine Python for testing, Go for performance-critical steps, and shell commands for deployment.</li>
<li><strong>Compile to <code>.pbc</code></strong> and run it in your CI pipeline to ensure consistent execution across environments.</li>
<li><strong>Store build artifacts</strong> (e.g., version numbers, timestamps) in <code>db</code> or <code>store{}</code> for auditing.</li>
</ul>
<p><strong>Example CI script:</strong></p>
<pre><code class="language-pidon">load env(ci.env)
type("Building project...")
cmd(true) command("make build")
{timestamp} = time()
store{({timestamp})}
type("Build completed at {timestamp}")
</code></pre>
<h3 data-heading="18.2 Microservices Orchestration">18.2 Microservices Orchestration</h3>
<ul>
<li><strong>Run PIDON as a sidecar</strong> to coordinate multiple microservices using <code>From ... &#x26;&#x26; Run</code> to invoke REST API clients, database migrations, or health checks.</li>
<li><strong>Use SharkTank routes</strong> to define event handlers that trigger service calls.</li>
<li><strong>Leverage addon wrappers</strong> to call language-specific client libraries (e.g., Python for requests, Go for concurrency).</li>
</ul>
<h3 data-heading="18.3 Data Processing and ETL">18.3 Data Processing and ETL</h3>
<ul>
<li><strong>Extract data</strong> via web fetching or file I/O.</li>
<li><strong>Transform data</strong> using Python or Rust wrappers for heavy computation.</li>
<li><strong>Load results</strong> into <code>db</code>, <code>ls</code>, or <code>store{}</code> for further analysis.</li>
<li><strong>Schedule batches</strong> using <code>to{}</code> or <code>repeat</code> loops with time tracking.</li>
</ul>
<p><strong>Example ETL pipeline:</strong></p>
<pre><code class="language-pidon">fetch raw_data = "https://api.example.com/data"
python"""
import json
data = json.loads('{raw_data}')
# process data
"""
store{({processed_data})}
type("ETL complete.")
</code></pre>
<h3 data-heading="18.4 Cross-Language Automation">18.4 Cross-Language Automation</h3>
<ul>
<li><strong>Automate workflows</strong> that require multiple languages: e.g., use Python for data science, Rust for safety-critical parsing, and JavaScript for UI updates.</li>
<li><strong>Inject variables</strong> seamlessly between languages, enabling a truly unified automation script.</li>
<li><strong>Compile and distribute</strong> the script as a single <code>.pbc</code> to all team members, eliminating language environment inconsistencies.</li>
</ul>
<hr>
<h2 data-heading="19. Troubleshooting Common Runtime and Deployment Issues">19. Troubleshooting Common Runtime and Deployment Issues</h2>
<p>This section expands on §7.3 with step-by-step solutions for real-world problems.</p>
<h3 data-heading="19.1 Runtime Missing or Version Mismatch">19.1 Runtime Missing or Version Mismatch</h3>
<p><strong>Symptoms</strong>: <code>pidon run</code> fails with "Runtime not found" or "Unsupported version".</p>
<p><strong>Resolution</strong>:</p>
<ol>
<li>Run <code>pidon vm list-runtimes</code> to see installed runtimes.</li>
<li>Install the missing runtime (e.g., Node.js for JavaScript, Python for Python).</li>
<li>If versions differ, update or use a compatible version.</li>
<li>For SharkTank languages, ensure you imported the correct submodule (e.g., <code>import SharkTank.javascript</code>).</li>
</ol>
<h3 data-heading="19.2 Bytecode Compatibility">19.2 Bytecode Compatibility</h3>
<p><strong>Symptoms</strong>: <code>.pbc</code> built on one OS fails on another (e.g., Windows vs. Linux).</p>
<p><strong>Resolution</strong>:</p>
<ul>
<li>PIDON bytecode is platform-independent, but some bundled resources (e.g., file paths) may be OS-specific. Use variables for paths instead of hardcoding.</li>
<li>Verify that the PVM version on the target matches or exceeds the build version (<code>pidon version</code>).</li>
<li>If using <code>From ... &#x26;&#x26; Run</code> with specific executables, ensure the executable exists on the target OS.</li>
</ul>
<h3 data-heading="19.3 Environment Variable Resolution">19.3 Environment Variable Resolution</h3>
<p><strong>Symptoms</strong>: <code>load env()</code> or <code>pidon env load</code> does not make variables available.</p>
<p><strong>Resolution</strong>:</p>
<ul>
<li>Check file permissions and path; ensure the file exists and is readable.</li>
<li>Use <code>type("$VAR")</code> inside a wrapper (e.g., Python's <code>os.environ</code>) to verify variable presence.</li>
<li>For <code>pidon env load</code>, ensure the command is run before <code>pidon run</code>.</li>
</ul>
<h3 data-heading="19.4 File and Directory Permissions">19.4 File and Directory Permissions</h3>
<p><strong>Symptoms</strong>: <code>Make</code>, <code>Del</code>, or <code>store{}</code> operations fail with permission errors.</p>
<p><strong>Resolution</strong>:</p>
<ul>
<li>Ensure the PVM process has write permissions to the target directory.</li>
<li>For <code>store{}</code>, the <code>.pidon/storage/</code> directory must exist and be writable; PIDON creates it automatically if it doesn't exist, but parent directory permissions matter.</li>
<li>On Linux/macOS, use <code>chmod</code> to grant appropriate permissions.</li>
</ul>
<h3 data-heading="19.5 Network and Firewall Issues">19.5 Network and Firewall Issues</h3>
<p><strong>Symptoms</strong>: <code>fetch</code> or web scraping times out or fails.</p>
<p><strong>Resolution</strong>:</p>
<ul>
<li>Check network connectivity and firewall rules.</li>
<li>Verify the URL is reachable; consider using a proxy if needed (not natively supported in PIDON; you can use Python's <code>requests</code> with proxies).</li>
<li>For HTTPS, ensure SSL certificates are trusted; you may need to use Python's <code>requests</code> with <code>verify=False</code> for testing (not recommended for production).</li>
</ul>
<hr>
<p><em>End of Specification</em></p>
<hr>
<p><strong>Changelog (v1.0):</strong></p>
<ul>
<li>Corrected SharkTank route syntax: replaced <code>Define</code> with <code>Def @routeName:</code> (with colon) for route definition, and <code>run</code> for activation. Added comprehensive examples and clarifications.</li>
<li>Fixed numerous syntax errors in code examples (missing <code>stop</code>, <code>&#x26;&#x26; Run</code>, <code>f""</code> usage, curly braces vs. quotes).</li>
<li>Enhanced consistency by adding warnings about <code>s""</code> interpolation, <code>store{}</code> variable vs. literal, and <code>cache.item()</code> usage.</li>
<li>Added five new sections (15–19) covering security best practices, performance optimization, advanced debugging, integration patterns, and comprehensive troubleshooting.</li>
<li>Updated Table of Contents and cross-references to reflect new sections.</li>
<li>Improved phrasing and corrected typographical errors throughout the document.</li>
<li>Added clarifications for SharkTank-specific commands (<code>throw error</code>, <code>return</code>, <code>Contain{}</code>, <code>spin()</code>).</li>
<li>Verified all internal references and CLI commands against the documented behavior.</li>
<li>Clarified that <code>Contain{}</code> blocks do not require <code>stop</code> as they are self-contained.</li>
<li>Updated all examples to use proper variable interpolation and file content syntax.</li>
<li>Added troubleshooting entries for SharkTank route-related issues.</li>
</ul><!--EndFragment-->
</body>
</html># PIDON coding language

*A comprehensive reference covering the PIDON language, its addon runtime model, the Pidon Virtual Machine (PVM), the `.pbc` bytecode deployment pipeline, the SharkTank extension module, and complete system requirements.*

---

## Table of Contents

- [[1. Introduction and Design Philosophy](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#1-introduction-and-design-philosophy)](#1-introduction-and-design-philosophy)
  - [[1.1 The Anchor Architecture](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#11-the-anchor-architecture)](#11-the-anchor-architecture)
  - [[1.2 Design Goals](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#12-design-goals)](#12-design-goals)
  - [[1.3 The Principle of Alternative Paths](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#13-the-principle-of-alternative-paths)](#13-the-principle-of-alternative-paths)
- [[2. Basic Syntax and Variables](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#2-basic-syntax-and-variables)](#2-basic-syntax-and-variables)
  - [[2.1 Variable Declaration and the Curly-Brace Rule](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#21-variable-declaration-and-the-curly-brace-rule)](#21-variable-declaration-and-the-curly-brace-rule)
  - [2.2 Standard Output: `type()`](#22-standard-output-type)
  - [2.3 The `s"..."` String Syntax](#23-the-s-string-syntax)
  - [2.4 Functions and Execution Control: `Define` and `stop`](#24-functions-and-execution-control-define-and-stop)
  - [[2.5 Mathematics](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#25-mathematics)](#25-mathematics)
  - [2.6 File-Content Syntax: the `f""` Prefix](#26-file-content-syntax-the-f-prefix)
  - [[2.7 Space-to-Underscore Processing](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#27-space-to-underscore-processing)](#27-space-to-underscore-processing)
- [[3. Data Management: Databases, Local Storage, and File I/O](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#3-data-management-databases-local-storage-and-file-io)](#3-data-management-databases-local-storage-and-file-io)
  - [3.1 Databases (`db`) versus Local Storage (`ls`)](#31-databases-db-versus-local-storage-ls)
  - [[3.2 Database Manipulation](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#32-database-manipulation)](#32-database-manipulation)
  - [[3.3 File Operations](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#33-file-operations)](#33-file-operations)
  - [3.4 Path Execution: `From ... && Run`](#34-path-execution-from---run)
  - [[3.5 Environment and Configuration Loading](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#35-environment-and-configuration-loading)](#35-environment-and-configuration-loading)
- [[4. Control Flow: Loops and Conditionals](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#4-control-flow-loops-and-conditionals)](#4-control-flow-loops-and-conditionals)
  - [[4.1 Conditional Logic](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#41-conditional-logic)](#41-conditional-logic)
  - [[4.2 Loops](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#42-loops)](#42-loops)
  - [4.3 Loop Iteration Counter: `/loop/`](#43-loop-iteration-counter-loop)
- [[5. Advanced Features](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#5-advanced-features)](#5-advanced-features)
  - [[5.1 User Interaction](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#51-user-interaction)](#51-user-interaction)
  - [[5.2 Web Fetching and Source Grabbing](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#52-web-fetching-and-source-grabbing)](#52-web-fetching-and-source-grabbing)
  - [[5.3 Meta-Programming](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#53-meta-programming)](#53-meta-programming)
  - [[5.4 Cross-Platform File Execution](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#54-cross-platform-file-execution)](#54-cross-platform-file-execution)
- [[6. The Addon and Wrapper System](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#6-the-addon-and-wrapper-system)](#6-the-addon-and-wrapper-system)
  - [[6.1 Importing Runtimes](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#61-importing-runtimes)](#61-importing-runtimes)
  - [[6.2 Wrapper Syntax](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#62-wrapper-syntax)](#62-wrapper-syntax)
  - [[6.3 The Wrapper Spacing Rule](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#63-the-wrapper-spacing-rule)](#63-the-wrapper-spacing-rule)
  - [[6.4 Variable Injection Across Runtimes](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#64-variable-injection-across-runtimes)](#64-variable-injection-across-runtimes)
  - [[6.5 Language-Specific Feature Notes](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#65-language-specific-feature-notes)](#65-language-specific-feature-notes)
  - [6.6 The Pidon Wrapper: `pidon"""..."""`](#66-the-pidon-wrapper-pidon)
  - [[6.7 Multi-Language Integration](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#67-multi-language-integration)](#67-multi-language-integration)
- [[7. Error Handling and Troubleshooting](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#7-error-handling-and-troubleshooting)](#7-error-handling-and-troubleshooting)
  - [[7.1 Silent Auto-Correction Engine](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#71-silent-auto-correction-engine)](#71-silent-auto-correction-engine)
  - [[7.2 Error-Control Variables](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#72-error-control-variables)](#72-error-control-variables)
  - [[7.3 Troubleshooting Reference](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#73-troubleshooting-reference)](#73-troubleshooting-reference)
  - [[7.4 Best Practices for Production Scripts](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#74-best-practices-for-production-scripts)](#74-best-practices-for-production-scripts)
  - [[7.5 Frequently Asked Questions](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#75-frequently-asked-questions)](#75-frequently-asked-questions)
- [[8. SharkTank Extension](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#8-sharktank-extension)](#8-sharktank-extension)
  - [[8.1 Overview and Import](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#81-overview-and-import)](#81-overview-and-import)
  - [[8.2 Range Loops](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#82-range-loops)](#82-range-loops)
  - [[8.3 Lists and Data Access](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#83-lists-and-data-access)](#83-lists-and-data-access)
  - [[8.4 Input Storage](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#84-input-storage)](#84-input-storage)
  - [[8.5 Containers](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#85-containers)](#85-containers)
  - [[8.6 Error Handling (Extended)](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#86-error-handling-extended)](#86-error-handling-extended)
  - [[8.7 Command Execution](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#87-command-execution)](#87-command-execution)
  - [[8.8 Time Function](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#88-time-function)](#88-time-function)
  - [8.9 Persistent Storage (`store{}`)](#89-persistent-storage-store)
  - [[8.10 Input Monitoring (Keylogger)](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#810-input-monitoring-keylogger)](#810-input-monitoring-keylogger)
  - [[8.11 Routes](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#811-routes)](#811-routes)
  - [[8.12 Cache](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#812-cache)](#812-cache)
  - [[8.13 Spin Function](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#813-spin-function)](#813-spin-function)
  - [[8.14 Bundled Addon Imports (Complete Documentation)](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#814-bundled-addon-imports-complete-documentation)](#814-bundled-addon-imports-complete-documentation)
  - [[8.15 Configuring SharkTank Imports](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#815-configuring-sharktank-imports)](#815-configuring-sharktank-imports)
- [[9. The CLI Surface and PVM Overview](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#9-the-cli-surface-and-pvm-overview)](#9-the-cli-surface-and-pvm-overview)
  - [[9.1 Deployment Flow](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#91-deployment-flow)](#91-deployment-flow)
  - [[9.2 Development Mode](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#92-development-mode)](#92-development-mode)
  - [[9.3 Direct Addon Execution](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#93-direct-addon-execution)](#93-direct-addon-execution)
  - [9.4 Building and Running `.pbc` Artifacts](#94-building-and-running-pbc-artifacts)
  - [[9.5 Bytecode Inspection and Debugging](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#95-bytecode-inspection-and-debugging)](#95-bytecode-inspection-and-debugging)
  - [[9.6 PVM Management](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#96-pvm-management)](#96-pvm-management)
  - [[9.7 Database and Local Storage CLI](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#97-database-and-local-storage-cli)](#97-database-and-local-storage-cli)
- [[10. Bytecode and Deployment](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#10-bytecode-and-deployment)](#10-bytecode-and-deployment)
  - [10.1 The `.pbc` Format](#101-the-pbc-format)
  - [[10.2 Compilation Pipeline](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#102-compilation-pipeline)](#102-compilation-pipeline)
  - [[10.3 Build-Time Flags](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#103-build-time-flags)](#103-build-time-flags)
  - [[10.4 Inspecting Compiled Bytecode](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#104-inspecting-compiled-bytecode)](#104-inspecting-compiled-bytecode)
  - [[10.5 Interactive Bytecode Debugging](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#105-interactive-bytecode-debugging)](#105-interactive-bytecode-debugging)
  - [10.6 Executing `.pbc` with Runtime Overrides](#106-executing-pbc-with-runtime-overrides)
  - [[10.7 Cross-Platform Deployment Patterns](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#107-cross-platform-deployment-patterns)](#107-cross-platform-deployment-patterns)
  - [[10.8 Bundled Resources and Unpack](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#108-bundled-resources-and-unpack)](#108-bundled-resources-and-unpack)
  - [[10.9 PVM Lifecycle and Operations](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#109-pvm-lifecycle-and-operations)](#109-pvm-lifecycle-and-operations)
- [[11. System Requirements and Hardware Specifications](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#11-system-requirements-and-hardware-specifications)](#11-system-requirements-and-hardware-specifications)
  - [[11.1 Minimum Requirements](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#111-minimum-requirements)](#111-minimum-requirements)
  - [[11.2 Recommended Requirements](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#112-recommended-requirements)](#112-recommended-requirements)
  - [[11.3 Per-Addon Resource Requirements](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#113-per-addon-resource-requirements)](#113-per-addon-resource-requirements)
  - [[11.4 Supported Operating Systems](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#114-supported-operating-systems)](#114-supported-operating-systems)
- [[12. Learning Tips and Tricks](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#12-learning-tips-and-tricks)](#12-learning-tips-and-tricks)
- [[13. Consolidated Reference Examples](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#13-consolidated-reference-examples)](#13-consolidated-reference-examples)
- [[14. Operational Runbook Summary](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#14-operational-runbook-summary)](#14-operational-runbook-summary)
- [[15. Security Best Practices and Compliance](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#15-security-best-practices-and-compliance)](#15-security-best-practices-and-compliance)
  - [[15.1 Handling Sensitive Data](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#151-handling-sensitive-data)](#151-handling-sensitive-data)
  - [15.2 Using `--obfuscate` and `--minify`](#152-using---obfuscate-and---minify)
  - [[15.3 Keylogger Legal and Ethical Considerations](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#153-keylogger-legal-and-ethical-considerations)](#153-keylogger-legal-and-ethical-considerations)
  - [[15.4 Secure Deployment Checklist](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#154-secure-deployment-checklist)](#154-secure-deployment-checklist)
- [[16. Performance Optimization and Profiling](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#16-performance-optimization-and-profiling)](#16-performance-optimization-and-profiling)
  - [[16.1 Lazy Loading and Selective Imports](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#161-lazy-loading-and-selective-imports)](#161-lazy-loading-and-selective-imports)
  - [[16.2 Profiling Scripts](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#162-profiling-scripts)](#162-profiling-scripts)
  - [[16.3 Memory Management with Multiple Runtimes](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#163-memory-management-with-multiple-runtimes)](#163-memory-management-with-multiple-runtimes)
  - [[16.4 Reducing Startup Time](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#164-reducing-startup-time)](#164-reducing-startup-time)
- [[17. Advanced Debugging and Diagnostics](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#17-advanced-debugging-and-diagnostics)](#17-advanced-debugging-and-diagnostics)
  - [17.1 Combining `pidon inspect`, `pidon debug`, and Verbose Mode](#171-combining-pidon-inspect-pidon-debug-and-verbose-mode)
  - [[17.2 Interpreting Error Logs](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#172-interpreting-error-logs)](#172-interpreting-error-logs)
  - [17.3 Using `--catch-all` and Error Logging](#173-using---catch-all-and-error-logging)
  - [[17.4 Remote Debugging via Web Socket](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#174-remote-debugging-via-web-socket)](#174-remote-debugging-via-web-socket)
- [[18. Integration Patterns and Enterprise Use Cases](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#18-integration-patterns-and-enterprise-use-cases)](#18-integration-patterns-and-enterprise-use-cases)
  - [[18.1 CI/CD Pipelines](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#181-cicd-pipelines)](#181-cicd-pipelines)
  - [[18.2 Microservices Orchestration](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#182-microservices-orchestration)](#182-microservices-orchestration)
  - [[18.3 Data Processing and ETL](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#183-data-processing-and-etl)](#183-data-processing-and-etl)
  - [[18.4 Cross-Language Automation](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#184-cross-language-automation)](#184-cross-language-automation)
- [[19. Troubleshooting Common Runtime and Deployment Issues](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#19-troubleshooting-common-runtime-and-deployment-issues)](#19-troubleshooting-common-runtime-and-deployment-issues)
  - [[19.1 Runtime Missing or Version Mismatch](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#191-runtime-missing-or-version-mismatch)](#191-runtime-missing-or-version-mismatch)
  - [[19.2 Bytecode Compatibility](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#192-bytecode-compatibility)](#192-bytecode-compatibility)
  - [[19.3 Environment Variable Resolution](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#193-environment-variable-resolution)](#193-environment-variable-resolution)
  - [[19.4 File and Directory Permissions](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#194-file-and-directory-permissions)](#194-file-and-directory-permissions)
  - [[19.5 Network and Firewall Issues](https://github.com/turtleboyagain120/PidonOS/wiki/Home/_edit#195-network-and-firewall-issues)](#195-network-and-firewall-issues)

---

## 1. Introduction and Design Philosophy

PIDON is a lightweight, multi-paradigm scripting language engineered to act as a universal orchestrator—referred to internally as an **Anchor**—for embedded language runtimes. By unifying the ergonomic strengths of Python, Go, Lua, Rust, JavaScript, TypeScript, React, and C under a single top-level syntax, PIDON allows developers to author one script that seamlessly delegates code blocks to multiple language engines without forcing the author to switch files, toolchains, or execution contexts.

The execution model is built around the **PIDON Virtual Machine (PVM)**. Human-readable `.pidon` source files are compiled into portable Pidon Bytecode (`.pbc`), which the PVM interprets across Windows, Linux, macOS, BSD, Docker, and cloud environments. This separation between source and bytecode enables a strict "write once, run anywhere" deployment pipeline: developers distribute `.pbc` artifacts, and the PVM running on the target platform resolves runtime-specific concerns such as addon availability, file paths, and environment variables.

### 1.1 The Anchor Architecture

The Anchor system is the architectural core of PIDON. Rather than reimplementing a competing runtime for every problem domain, PIDON functions as a dispatcher. When the parser encounters a language wrapper (e.g., `python"""..."""`, `lua"""..."""`, `rust"""..."""`, `golang"""..."""`, `javascript"""..."""`, `typescript"""..."""`, `c"""..."""`, or `react"""..."""`), it isolates the inner content as raw plain text, identifies the active addon runtime via the prior `import` declaration, and hands the block off to that runtime for execution. The result is then re-injected into PIDON's shared variable scope, allowing subsequent PIDON logic—and subsequent addon blocks in different languages—to consume it.

> **Architectural Note — Lazy Runtime Loading**
> Addon runtimes are not loaded at process start. The PVM defers loading a runtime until the parser encounters the first wrapper for that language. This keeps small scripts fast and avoids the memory cost of, for example, instantiating a Rust toolchain when a script only ever uses embedded Python.

### 1.2 Design Goals

- Compile once into portable `.pbc` bytecode that runs on any PVM-equipped host.
- Automatically load imported language runtimes only when the corresponding wrapper is first encountered.
- Execute PIDON's native commands while delegating wrapped code to any supported language without escape-character friction.
- Maintain a lightweight, fast, and platform-independent runtime footprint.
- Provide a single, unified variable scope that crosses language boundaries through plain-text injection.
- Support optional module bundling so developers can include only the runtimes they need.

### 1.3 The Principle of Alternative Paths

A defining characteristic of PIDON is that **there is almost always more than one way to accomplish a given task**. Throughout this specification, primary solutions are accompanied by their alternatives so that developers can select the approach best suited to their use case. Examples include:

- **Storage**: choosing `db` (persistent database file) versus `ls` (volatile local storage) versus `store{}` (SharkTank JSON persistence) for state retention.
- **File generation**: choosing `let db ... = f"..."` (database with embedded content) versus `Make ...; Content: f"..."` (physical text file).
- **Addons**: choosing inline single-line wrappers (`python"""print('hi')"""`) versus multi-line wrapped blocks for longer code.
- **Loops**: choosing a standard `while` or `for` construct versus the `repeat N of x` syntax versus SharkTank's `to{}` range loop for counted iterations.
- **Output**: choosing `type("...")` for plain interpolated strings versus `type(s"...")` for raw math, Python evaluations, or direct concatenations.

When two paths exist, this document explicitly contrasts them and explains the trade-offs.

---

## 2. Basic Syntax and Variables

### 2.1 Variable Declaration and the Curly-Brace Rule

Every variable in PIDON—whether being declared, assigned, or referenced—must be wrapped in curly braces. This is the single most important syntactic rule in the language and applies universally across assignments, function calls, conditionals, loops, and injections into addon wrappers.

```pidon
{variable_name} = "value"
type({variable_name})
```

> **Warning — Forgetting the Curly Braces**
> A statement such as `type(variable_name)` (without braces) will not resolve the variable. The PIDON pre-processor only recognizes `{...}` as a variable token; bare identifiers are treated as literal text and will produce unexpected output or silent auto-correction (see §7).

> **Critical Rule — Quotes vs. Curly Braces**
> `"text"` is always a literal string. `{variable}` is always a variable reference. This rule applies universally across every PIDON feature, including `type()`, `store{}`, `cache.item()`, `command()`, and all addon wrappers. Never confuse the two.

### 2.2 Standard Output: `type()`

The `type()` function is PIDON's primary console-output mechanism. It is functionally equivalent to Python's `print()`, accepting either a literal string or a `{variable}` reference. Inside a `type("...")` call, PIDON performs standard variable interpolation: any `{variable}` token inside the quoted string is resolved to its current value before output.

```pidon
{name} = "Alice"
type("Hello, {name}")
```

### 2.3 The `s"..."` String Syntax

PIDON provides a secondary string form, `s"..."`, for cases where the string must carry **raw math operations, Python-style evaluations, or direct concatenations** that should be evaluated rather than treated as plain text. The `s` prefix signals to the engine that the enclosed content is a computed expression rather than a literal.

The canonical structural example is:

```pidon
type(s"the final result is " {number one} + {number 2} ".)")
```

In this form, the engine concatenates the literal prefix `"the final result is "`, evaluates the math operation `{number one} + {number 2}`, and appends the literal suffix `".)"`.

> **Critical Drawback — No Variable Interpolation Inside `s"..."`**
> Unlike standard `type("...")` strings, **any PIDON variable wrapped in `{}` inside an `s"..."` string will not be parsed** and will instead be emitted as raw literal brackets. For example:
>
> ```pidon
> {username} = "john"
> type(s"hello {username}")
> ```
>
> This outputs exactly `hello {username}`, **not** `hello john`. To inject variables into an `s"..."` string, they must participate in the evaluated expression itself (e.g., `s"hello " + {username}`), not appear as bracket tokens inside the quoted portion.

### 2.4 Functions and Execution Control: `Define` and `stop`

- `Define {function_name}` creates a named function, analogous to Python's `def`. All lines following a `Define` declaration are considered part of the function body.
- `stop` halts the current execution scope. When used inside a `Define` block, it terminates the function. When used at the top level, it ends the script.

> **Warning — Missing `stop` After `Define`**
> Every `Define` block **must** be terminated with `stop`. Without it, the parser will treat every subsequent line in the file—including unrelated top-level code—as part of the function body. This is one of the most common silent-failure modes in PIDON. If a script appears to do nothing when run, check that every `Define` is paired with a `stop`.

```pidon
Define greet_user
    type("Welcome back.")
stop

type("Script continues here after the function.")
stop
```

### 2.5 Mathematics

Mathematical operators behave identically to Python's, including standard precedence (multiplication and division bind tighter than addition and subtraction). Spacing around operators is recommended for readability and processing efficiency but is not strictly required.

| Operator | Meaning |
|----------|---------|
| `+` | Addition |
| `-` | Subtraction |
| `x` or `*` | Multiplication |
| `/` | Division |

```pidon
{result} = 1 + 2 + 3 / 2 + 1 * 5
```

### 2.6 File-Content Syntax: the `f""` Prefix

When a string represents **file content or a database string definition**, it must be prefixed with `f` and enclosed in double quotes. The `f` prefix tells the engine that the enclosed text is payload data destined for a file or database, not a transient string variable.

```pidon
f"{content here}"
```

> **Architectural Note — `f""` Is Not Python's f-string**
> Although the syntax resembles Python's f-string, PIDON's `f""` is semantically different: it signals **file-destined content** and still permits `{variable}` interpolation inside the quotes. The `f` is a marker, not a formatter.

> **Warning — Omitting `f""` on File Operations**
> Commands such as `Make` and `let db ... = ...` expect an `f""` payload. Supplying a bare variable or a plain quoted string will cause the engine to either silently coerce the input or refuse to write the file, depending on context. Always use `f"..."` for content payloads.

### 2.7 Space-to-Underscore Processing

For any internal operation that cannot natively accept spaces—most notably file-name generation and database-key normalization—the engine silently replaces the space character (`" "`) with an underscore (`"_"`) before performing the operation. This behavior is automatic and requires no manual intervention.

```pidon
{messy_name} = "My New File"
Make {messy_name}.txt; Content: f"Data logged"
```

The file is written as `My_New_File.txt`, not `My New File.txt`. This rule is consolidated here and applies wherever the engine encounters a space-bearing identifier in a context that disallows spaces.

> **Note — Disabling Space Processing**
> The CLI flag `pidon run --no-space-process [file.pbc]` disables this behavior globally. See §9 and §10.6 for details.

---

## 3. Data Management: Databases, Local Storage, and File I/O

PIDON interacts directly with the local filesystem through two parallel abstractions: **databases** (`db`) for persistent on-disk storage and **local storage** (`ls`) for volatile, session-scoped state. Files are manipulated through a separate family of `Make`, `Del`, `Search`, and `From` commands. SharkTank additionally offers `store{}` for JSON-based persistence (§8.9).

### 3.1 Databases (`db`) versus Local Storage (`ls`)

The choice between `db` and `ls` is the first storage decision a PIDON developer must make. Both use the same `let` declaration syntax, but their lifetimes differ:

| Property | `db` | `ls` |
|----------|------|------|
| Persistence | Persistent on disk; survives restarts. | Volatile; cleared when the PVM session ends. |
| Typical use | Configuration, exports, archived state. | Session cache, intermediate computations. |
| Deletion | `del db {name}` or `pidon db wipe`. | `del ls {name}` or `pidon ls clear`. |
| Clipboard bridge | Supported via `copy.clipbord db(...)`. | Not directly supported. |

> **Alternative Paths**
> If you need data to outlive the script, use `db`. If you only need a scratch buffer for the current session, use `ls`. If you need JSON-based persistent storage with minimal syntax, use SharkTank's `store{}` (§8.9). The three are not interchangeable.

#### 3.1.1 Declaration

- `let {db|ls} {variable_name} = {addon_name}` — Creates a database or local-storage slot bound to a runtime addon identifier (e.g., `python`). The addon identifier may be any string and serves as a tagging mechanism.
- `let {db|ls} {file_name} = f"{file_code}"` — Creates a database or local-storage slot pre-populated with file content.

```pidon
type("Allocating local storage...")
let ls session_cache = python
{session_cache} = "user_id=99, status=active, theme=dark"
type("Cache populated: {session_cache}")

type("Exporting to permanent database...")
let db permanent_backup = f"{session_cache}"
type("Database created successfully.")

type("Cleaning up volatile memory...")
del ls {session_cache}
type("Session archived and memory cleared.")
stop
```

#### 3.1.2 Deletion

- `del db {name}` — Deletes a database.
- `del ls {name}` — Deletes a local-storage entry.

### 3.2 Database Manipulation

Once a database exists, PIDON offers three dedicated manipulation primitives.

- `edit.db({db_name}); rechange("{new_content}")` — Dynamically updates the string contents of the named database.
- `copy.clipbord db({db_name})` — Copies the entire contents of the database to the host operating system's native clipboard. The data can then be pasted into any external application.
- `warn db({db_name})` — Triggers a JavaScript-style warning dialog displaying the database's current contents.

```pidon
type("Loading database module...")
let db user_config = f"status=offline, level=1"
type("Initial state: {user_config}")

type("Applying dynamic patch...")
edit.db(user_config); rechange("status=online, level=5")
type("Patch applied successfully.")

warn db(user_config)
copy.clipbord db(user_config)
type("Database modification and clipboard alert sequence finished.")
stop
```

> **Warning — Omitting `rechange(...)` After `edit.db(...)`**
> The `edit.db(...)` call must be immediately followed by `; rechange("...")`. Issuing `edit.db(...)` alone has no effect and will not produce an error, leading to silent no-ops that are difficult to diagnose.

### 3.3 File Operations

Physical files on disk are addressed through dedicated commands distinct from the `db`/`ls` system.

#### 3.3.1 File Creation: `Make` versus `let db`

The language provides two distinct paths for materializing content on disk, and choosing between them is a recurring decision:

- `Make {file_name}; Content: f"{content}"` — Creates a **physical file** in the working directory with the specified content.
- `let db {name} = f"{content}"` — Creates a **database entry** (persistent, but accessed through the `db` API rather than as a free-standing file).

> **Alternative Paths**
> Use `Make` when the deliverable is a normal file that other tools (editors, build systems, scripts) will read directly. Use `let db` when the content should be managed, edited, or clipboard-bridged through PIDON's database API. The two are not interchangeable.

```pidon
{messy_name} = "My New File"
Make {messy_name}.txt; Content: f"Data logged"
type("File generated. Check your directory for My_New_File.txt")
stop
```

> **Note — File-Name Sanitization**
> The `Make` command invokes the space-to-underscore engine (§2.7). `"My New File"` becomes `My_New_File.txt` on disk.

#### 3.3.2 File Viewing

- `file.ViewCode({file_name})` — Prints the contents of the specified file to the terminal.

#### 3.3.3 File Deletion

- `Del({folder_name}; {file_name}) && Run` — Deletes a specific file located inside the specified folder.
- `Del({folder_name}) && Run` — Deletes an entire folder when `{file_name}` is omitted.

> **Warning — The `&& Run` Flag Is Mandatory**
> The `Del(...)` command is **not** executed until the `&& Run` flag is appended. Without `&& Run`, the command is parsed but no deletion occurs. This is a deliberate safety mechanism: it prevents accidental data loss from a partially-typed command. If a deletion appears not to happen, verify that `&& Run` is present.

```pidon
{target_folder} = "System"
{target_file} = "temp_logs.txt"
Del({target_folder}; {target_file}) && Run
type("Operation complete. {target_file} is permanently gone.")
stop
```

#### 3.3.4 Search and Destroy

- `Search("{folder_name}") && del` — Scans the local filesystem for a folder matching the given name and deletes it upon discovery. The command emits `Found {folder_name}` when a match is located.

```pidon
type("Activating autonomous sweeper...")
Search("old_system_backup") && del
type("Sweep complete.")
stop
```

> **Warning — `&& del` Is Immediate**
> Unlike `Del(...)`, `Search(...) && del` does not require a separate `Run` flag. The `&& del` suffix is itself the execution trigger. Confusing the two syntaxes is a common source of unexpected behavior.

### 3.4 Path Execution: `From ... && Run`

The `From` construct navigates a path chain and executes the terminal target. Each path segment is separated by `; &&`. The final `&& Run` triggers execution.

- `From {path}; && {path}; && Run` — Navigates through folders and executes the target file.
- Additional `&&` and `;` segments may be appended to descend deeper into the directory tree.

```pidon
type("Locating external executable...")
From System; && Applications; && Utilities; && helper_tool.exe && Run
type("Execution handoff complete.")
stop
```

> **Warning — Omitting `&& Run` on `From` Chains**
> As with `Del(...)`, the `From` navigation chain will not execute the target file unless `&& Run` is present. A `From ... ; && ...` chain without `&& Run` is a no-op.

### 3.5 Environment and Configuration Loading

PIDON can ingest external configuration files in three formats. When the working directory contains exactly one matching file, the parentheses may be empty; when multiple candidate files exist, the filename must be supplied inside the parentheses.

- `load xml()` — Loads an XML file from the current folder.
- `load env()` — Loads an environment file.
- `load html()` — Loads an HTML file.

```pidon
type("Loading deployment environment...")
load env(production.env)
type("Environment variables absorbed.")

let ls app_config = python
{app_config} = "env_loaded=true"
type("Configuration pipeline complete.")
stop
```

---

## 4. Control Flow: Loops and Conditionals

### 4.1 Conditional Logic

PIDON supplies a standard `if/then/else` family plus an alternative `Try` form for guarded execution.

- `if {var} == {condition} then ... else ...` — Standard conditional. The `then` keyword introduces the true branch; `else` introduces the false branch.
- `eilf` — PIDON's equivalent of Python's `elif`. Use it to chain additional conditions after an `if` without nesting.
- `Try {command}` — Attempts to execute a command safely. If the command fails, control falls through without raising a fatal error.

```pidon
type("Initializing user session...")
Input({username}, Please enter your username:)
Fetch response = input(text)
type("Verifying credentials...")
if {response} == "admin" then
    type("Access granted. Welcome back, {response}.")
else
    type("Guest access granted. Hello, {response}.")
stop
```

### 4.2 Loops

PIDON provides three looping constructs. The choice among them is largely stylistic, though `repeat` is preferred when the iteration count is known in advance. SharkTank's `to{}` range loop (§8.2) provides an additional option for numeric ranges.

#### 4.2.1 `while` Loop

- `while {var} == {condition}` — Repeats the body while the condition remains true. The body must contain logic that eventually falsifies the condition, or the loop will run indefinitely.

```pidon
{system_active} = true
{count} = 0
type("Starting background listener...")
while {system_active} == true
    {count} = {count} + 1
    type("Listening... tick {count}")
    if {count} == 3 then
        {system_active} = false
stop
type("Listener shut down gracefully.")
stop
```

#### 4.2.2 `for` Loop

- `for {x} = true;` — Repeats the body as long as `{x}` evaluates to true. As with `while`, the body is responsible for mutating `{x}` to terminate the loop.

#### 4.2.3 `repeat` Loop

- `repeat {number} of x` — Repeats the body exactly `{number}` times. The `of x` suffix is optional and exists for readability.

> **Alternative Paths — `repeat` versus `while`/`for`**
> When the iteration count is a known constant, `repeat` is preferred because it eliminates the need to maintain a counter variable and a termination condition. When the termination condition is data-dependent (e.g., "loop until the user types `quit`"), `while` or `for` is the correct choice.

```pidon
type("Starting batch processor...")
repeat 5 of x
    {rantimes} = /loop/
    type("Processing item {rantimes} of 5...")
stop
type("Batch processing finalized successfully.")
stop
```

### 4.3 Loop Iteration Counter: `/loop/`

- `{var} = /loop/` — Assigns to `{var}` the current iteration index of the enclosing loop. The `/loop/` tag is a special engine value that resolves to an integer reflecting how many times the loop body has executed, starting from 1.

> **Warning — `/loop/` Only Valid Inside a Loop**
> Using `/loop/` outside of any `while`, `for`, `repeat`, or `to{}` block returns an undefined value and may trigger silent auto-correction (§7). Always scope `/loop/` assignments to the body of a loop.

---

## 5. Advanced Features

### 5.1 User Interaction

- `Input({var}, {prompt})` — Renders an input field to the user with the given prompt. The result is captured into `{var}` via the `Fetch` mechanism below.
- `Fetch response = input(text)` — Captures the user's typed input and stores it in `{response}`. The `text` keyword denotes that the input should be treated as a string.
- `Warn({var}, {message})` — Displays a JavaScript-style alert dialog containing the variable and the supplied message.

```pidon
{status1} = "Disk Space Low"
{status2} = "Memory Overload"
type("Triggering critical alert queue...")
Warn({status1}, Warning: {status1}!)
Warn({status2}, Fatal: {status2}!)
type("All alerts have been displayed.")
stop
```

### 5.2 Web Fetching and Source Grabbing

PIDON can retrieve data from the network through three mechanisms with different scopes.

- `fetch {var} = {website}` — Fetches data from a URL stored in a variable. The default target is the JavaScript console-log stream of the page; this is the preferred mechanism for capturing runtime browser output.
- `Get source` — Performs a raw scrape of a URL, downloading the raw HTML, CSS, and JavaScript and saving it directly to a physical local file.
- `Request("{response}") to {folder}; {file} && run` — Sends a request to a specific local folder or file (for example, an AI inference folder) and retrieves the resulting response. This command is **CLI-only** and is not available inside a `.pidon` script.

```pidon
{target_url} = "https://example.com/data"
type("Connecting to: {target_url}...")
fetch network_logs = {target_url}
type("Data captured. Generating local report...")
Make web_report.txt; Content: f"Fetched Logs: {network_logs}"
type("Report saved to web_report.txt.")
stop
```

### 5.3 Meta-Programming

PIDON can introspect its own source code at runtime, enabling self-modifying and self-documenting scripts.

- `{var} = fetch from.code(Define {function_name}) str` — Retrieves the raw string value of a previously defined function, including all lines from `Define` to the terminating `stop`. The `str` suffix forces the result into a plain string.
- `{var} = /script.ran/` — Stores the identifier of the last script that was executed by the PVM. Useful for audit logging and chained-script pipelines.

```pidon
Define math_logic
    type("Calculating...")
    {x} = 5 + 5
stop

type("Extracting source code from definition...")
{raw_source} = fetch from.code(Define math_logic) str
type("Source acquired. Writing to file...")
Make source_dump.txt; Content: f"{raw_source}"
type("Meta-programming dump complete.")
stop
```

> **Warning — `from.code()` Requires the Function to Be `Define`d First**
> The `fetch from.code(Define {name}) str` form looks up the function by name in the parsed AST. If `{name}` has not been declared via `Define` earlier in the script, the fetch returns an empty string without raising an error.

### 5.4 Cross-Platform File Execution

As introduced in §3.4, the `From ... && Run` construct permits PIDON to invoke external executables across platforms. Because the PVM resolves path separators at runtime, the same script can target `.exe` files on Windows and equivalent binaries on Unix-like systems, provided the path segments match the host's directory layout.

```pidon
type("Locating external executable...")
From System; && Applications; && Utilities; && helper_tool.exe && Run
type("Execution handoff complete.")
type("Helper tool is now running independently.")
stop
```

---

## 6. The Addon and Wrapper System

The addon system is the mechanism by which PIDON fulfills its Anchor role. Imported languages become **runtime addons**: their engines are loaded on demand, and their code is enclosed in language-specific triple-quote wrappers that isolate the inner text from PIDON's own parser.

### 6.1 Importing Runtimes

Core PIDON supports the following imports:

- `import python` — Imports Python's math, logic, and standard library.
- `import lua` — Imports Lua's gaming-oriented logic and table primitives.
- `import golang` — Imports Go's concurrency model and standard library.
- `import rust` — Imports Rust's strict type system and zero-cost abstractions.

SharkTank (§8) additionally provides:

- `import SharkTank` — Core SharkTank features plus optional bundled addons (see §8.14, §8.15).
- `import keylogger` — Input monitoring (requires separate import and user consent).

> **Warning — Addon Code Requires `import`**
> You **must** issue the `import {language}` declaration before writing any wrapper for that language. The parser does not infer the target runtime from the wrapper alone; the `import` statement is what binds the wrapper to a loaded engine. Omitting `import` causes the wrapper's content to be silently ignored or misrouted.

### 6.2 Wrapper Syntax

Imported code must be enclosed in its designated language wrapper. The primary wrappers are:

| Language | Wrapper |
|----------|---------|
| Python | `python"""..."""` |
| Lua | `lua"""..."""` |
| Rust | `rust"""..."""` |
| Go | `golang"""..."""` |
| JavaScript | `javascript"""..."""` |
| TypeScript | `typescript"""..."""` |
| C | `c"""..."""` |
| React | `react"""..."""` |

The content inside a wrapper is treated as **raw plain text**. It is passed directly to the appropriate runtime without being parsed as PIDON syntax. This is what allows Rust's mandatory double quotes, Lua's curly-brace tables, Go's slice literals, JavaScript's template literals, TypeScript's type annotations, C's preprocessor directives, and React's JSX syntax to coexist with PIDON's own `{variable}` and `f""` conventions without escape-character collisions.

### 6.3 The Wrapper Spacing Rule

The spacing rules for wrappers depend entirely on the length of the enclosed code block. This is the most frequently misapplied rule in the language.

- **One line of code**: Inline formatting is permitted. No newlines are required between the opening `"""` and the closing `"""`.
- **Two or more lines of code**: A newline is **strictly required** immediately after the opening `"""` and immediately before the closing `"""`. Omitting these newlines causes the parser to misidentify the wrapper boundaries and silently drop or mangle the enclosed code.

> **Alternative Paths — Single-Line Inline versus Multi-Line Block**
> For short, single-statement code (e.g., a one-line `print`), the inline form `python"""print('hi')"""` is preferred for compactness. For anything spanning two or more statements, the multi-line block form is mandatory. Mixing the two—placing multi-line content on a single line—will fail.

**Single-line example:**

```pidon
python"""print('hello')"""
```

**Multi-line example (correct):**

```pidon
import python
python"""
import math
result = math.sqrt(16)
print(result)
"""
type("Math done")
stop
```

**Multi-line example (incorrect — will fail):**

```pidon
import python
python"""import math
result = math.sqrt(16)
print(result)"""
```

The incorrect example omits the newline after the opening `"""`, violating the spacing rule.

### 6.4 Variable Injection Across Runtimes

PIDON supports seamless variable injection between its own environment and embedded runtimes. The engine treats PIDON variables as plain text and substitutes them directly inside the wrapper without requiring escape characters. To use this, define a PIDON variable and reference its exact `{name}` inside the wrapper; the embedded language receives the resolved string or number at execution time.

```pidon
{my_var} = "Pidon Data"
python"""
print('Received: {my_var}')
"""
```

#### 6.4.1 Language-Specific Injection Quirks

For languages whose string syntax requires **double quotes**—notably Rust, Go, and C—the triple-quote wrapper allows clean variable injection without escape characters. The PIDON variable's resolved value is substituted directly into the double-quoted string at runtime.

**Rust:**

```pidon
{input} = "Rust"
import rust
rust"""
let data = "{input}";
println!("Got {}", data);
"""
type("Done")
stop
```

**Go:**

```pidon
{greeting} = "Hello"
import golang
golang"""
msg := "{greeting}"
fmt.Println(msg)
"""
type("Done")
stop
```

**C:**

```pidon
{value} = "42"
import c
c"""
#include <stdio.h>
int main() {
    printf("Value: %s\n", "{value}");
    return 0;
}
"""
type("Done")
stop
```

**JavaScript:**

```pidon
{name} = "Alice"
javascript"""
console.log('Hello, {name}');
"""
type("Done")
stop
```

**TypeScript:**

```pidon
{user} = "Bob"
typescript"""
const userName: string = '{user}';
console.log(`User: ${userName}`);
"""
type("Done")
stop
```

> **Architectural Note — Plain-Text Integrity**
> Because the wrapper content is treated as plain text, double quotes and language-specific syntax are never confused with PIDON's own string delimiters. The substitution of `{variable}` occurs as a textual replacement before the runtime ever sees the code; the runtime therefore receives a syntactically valid string literal with no escape backslashes required.

### 6.5 Language-Specific Feature Notes

#### 6.5.1 Python

Python code is written normally inside `python"""..."""` blocks. **Use single quotes** for strings inside the block to preserve plain-text integrity and avoid any ambiguity with the wrapper's triple double-quotes.

```pidon
import python
python"""
import math
result = math.sqrt(16)
print(result)
"""
type("Math done")
stop
```

Python lists, error handling, and standard library calls all behave identically to their native Python counterparts because the block is handed to the Python runtime verbatim.

```pidon
import python
python"""
my_list = [1, 2, 3]
my_list.append(4)
print(my_list)
"""
type("List updated")
stop
```

```pidon
import python
python"""
try:
    x = 1 / 0
except:
    print('Error')
"""
type("Caught")
stop
```

#### 6.5.2 Lua

For Lua, **use single quotes** inside the wrapper. This prevents the PIDON parser from mistaking internal Lua strings for the end of the triple-quote block. Lua tables—whose curly-brace syntax would otherwise collide with PIDON's `{variable}` rule—work correctly because the entire wrapper is plain text and is not parsed for PIDON tokens.

```pidon
import lua
lua"""
local message = 'Lua is running'
print(message)
"""
type("Back to Pidon")
{status} = "ok"
stop
```

Lua loops and string-library functions behave identically:

```pidon
import lua
lua"""
for i = 1, 3 do
    print('Lua loop: ' .. i)
end
"""
type("Loop done")
stop
```

```pidon
import lua
lua"""
local t = {a=1, b=2}
print(t.a)
print(t.b)
"""
type("Table read")
stop
```

```pidon
import lua
lua"""
local s = 'hello world'
local upper = string.upper(s)
print(upper)
"""
type("String done")
stop
```

#### 6.5.3 Rust

Rust's strict requirement for double-quoted strings is safely accommodated by the triple-quote wrapper. Because the wrapper content is plain text, Rust's macro brackets (`vec![...]`, `println!("{:?}", ...)`) and double quotes coexist without escape backslashes.

```pidon
import rust
rust"""
let x = 10;
println!("Rust value: {}", x);
"""
type("Rust finished")
{val} = 5
stop
```

```pidon
import rust
rust"""
let mut v = vec![1, 2];
v.push(3);
println!("{:?}", v);
"""
type("Vector done")
stop
```

```pidon
import rust
rust"""
let num_str = "42";
let parsed: i32 = num_str.parse().unwrap();
println!("{}", parsed + 1);
"""
type("Parsed")
stop
```

#### 6.5.4 Go

Go's double-quoted strings, slice literals, and goroutine syntax are all safely enclosed by the triple-quote wrapper. Variable injection from PIDON into Go string literals works the same way as with Rust.

```pidon
import golang
golang"""
msg := "Go is active"
fmt.Println(msg)
"""
type("Go finished")
{go_var} = "test"
stop
```

```pidon
import golang
golang"""
s := []int{1, 2, 3}
s = append(s, 4)
fmt.Println(s)
"""
type("Slice done")
stop
```

```pidon
import golang
golang"""
go func() {
    fmt.Println("Goroutine")
}()
"""
type("Fired")
stop
```

#### 6.5.5 JavaScript (via SharkTank)

JavaScript code inside `javascript"""..."""` blocks uses standard JavaScript syntax. **Use single quotes** for strings to avoid conflicts with the triple-quote wrapper. Template literals (backticks) work natively.

```pidon
import SharkTank

javascript"""
const data = { user: 'Alice', score: 95 };
console.log(data.user);
console.log(`Score: ${data.score}`);
"""
type("JavaScript done")
stop
```

JavaScript arrays, objects, and functions behave identically to their native counterparts:

```pidon
import SharkTank

javascript"""
const items = ['a', 'b', 'c'];
items.push('d');
items.forEach(item => console.log(item));
"""
type("Array done")
stop
```

#### 6.5.6 TypeScript (via SharkTank)

TypeScript code inside `typescript"""..."""` blocks uses standard TypeScript syntax with type annotations. Use single quotes for string literals.

```pidon
import SharkTank

typescript"""
interface User {
    name: string;
    age: number;
}

const user: User = { name: 'Alice', age: 30 };
console.log(user.name);
"""
type("TypeScript done")
stop
```

TypeScript's type checking catches errors before runtime:

```pidon
import SharkTank

typescript"""
function add(a: number, b: number): number {
    return a + b;
}

console.log(add(5, 10));
"""
type("Type-safe addition done")
stop
```

#### 6.5.7 C (via SharkTank)

C code inside `c"""..."""` blocks uses standard C syntax. Include headers and define functions as needed. Variable injection works with double-quoted strings.

```pidon
import SharkTank

{name} = "PIDON"
c"""
#include <stdio.h>

int main() {
    printf("Hello from %s\n", "{name}");
    return 0;
}
"""
type("C done")
stop
```

C arrays, structs, and pointers work natively:

```pidon
import SharkTank

c"""
#include <stdio.h>

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int sum = 0;
    for (int i = 0; i < 5; i++) {
        sum += arr[i];
    }
    printf("Sum: %d\n", sum);
    return 0;
}
"""
type("C array sum done")
stop
```

#### 6.5.8 React (via SharkTank)

React code inside `react"""..."""` blocks supports JSX syntax for building UI components. The React runtime must be available on the host.

```pidon
import SharkTank

react"""
const App = () => {
    const [count, setCount] = React.useState(0);
    return (
        <button onClick={() => setCount(count + 1)}>
            Clicked {count} times
        </button>
    );
};
"""
type("React component defined")
stop
```

### 6.6 The Pidon Wrapper: `pidon"""..."""`

The optional `pidon"""..."""` wrapper separates PIDON's own syntax from addon syntax within a single file, avoiding quote clashes and improving visual separation. It is most useful when one or more addons are active and the author wishes to demarcate which blocks are native PIDON.

```pidon
import python
pidon"""
{apples} = 10
type("I have {apples}")
"""
type("Done")
{x} = true
stop
```

> **Architectural Note — The `--strict` Flag**
> The CLI flag `pidon run --strict [file.pbc]` forces the requirement of `pidon"""..."""` wrappers for any native PIDON code in a script that also imports addons. Under `--strict`, unwrapped PIDON code in an addon-active script will be rejected at parse time. See §9 and §10.6.

### 6.7 Multi-Language Integration

Multiple languages may be imported in a single script and mixed freely. The same PIDON variable scope is shared across all runtimes, enabling true polyglot programs.

```pidon
import python
import lua
python"""print('Python')"""
lua"""print('Lua')"""
type("Pidon")
{x} = 1
{y} = 2
stop
```

For complex polyglot applications, a single PIDON variable can be read and transformed by multiple runtimes in sequence:

```pidon
import python
import lua
{shared_data} = "Polyglot_Success"
type("Anchor initialized with: {shared_data}")
python"""
parsed = '{shared_data}'.replace('_', ' ')
print('Python parsed:', parsed)
"""
lua"""
local t = {status = '{shared_data}'}
for k, v in pairs(t) do print('Lua sees: ' .. v) end
"""
type("All runtimes synchronized successfully.")
stop
```

With SharkTank, even more languages can participate:

```pidon
import SharkTank
import python

{data} = "Unified"

python"""
print(f'Python: {data}')
"""

javascript"""
console.log('JavaScript: {data}');
"""

typescript"""
const value: string = '{data}';
console.log('TypeScript: ' + value);
"""

c"""
#include <stdio.h>
int main() {
    printf("C: %s\n", "{data}");
    return 0;
}
"""

type("Five languages synchronized.")
stop
```

---

## 7. Error Handling and Troubleshooting

### 7.1 Silent Auto-Correction Engine

By default, PIDON's error handling operates **silently**. The engine attempts to recognize the intent of broken code and auto-corrects it at runtime. When an auto-correction occurs, the engine emits orange text in the CLI describing what was fixed. This behavior is convenient for rapid prototyping but can mask real bugs; production scripts should generally disable it.

### 7.2 Error-Control Variables

- `{dont fix}` — Place this on the first line of a script to disable silent auto-correction for the remainder of execution.
- `{stop on error} = (/error=stop/)` — Forces the script to halt immediately when an error occurs, overriding the auto-correct feature entirely.
- `If x = faolse then type("hello world) Else: type("Hello World")` — A demonstration of the auto-correction engine in action. The left side contains deliberate errors (`faolse`, unbalanced quote). If the broken code on the left fails to parse, the engine executes the corrected version on the right.
- `fetch {error} = type("/last_error/")` — Fetches the details of the most recent error that occurred during execution.
- `{debug} = (/fetch --{N} commands/)` — Fetches the last `N` commands executed by the engine. Useful for reconstructing the sequence of operations that led to a failure.
- `{verbose} = /verbose output/` — Enables verbose mode, emitting all background engine processes to the terminal in real time.

```pidon
{dont fix} = true
type("Forcing error handling engine to stand down...")
If x = faolse then type("hello world) Else: type("Hello World")
type("Fetching execution history...")
{debug} = (/fetch --3 commands/)
type("Debug log captured.")
stop
```

### 7.3 Troubleshooting Reference

| Symptom | Likely Cause | Resolution |
|---------|--------------|------------|
| Script appears to do nothing; subsequent code never runs. | Missing `stop` after a `Define` block. | Add `stop` on the line that terminates every `Define`. |
| Variable prints literally as `{name}` instead of its value. | Used `s"..."` instead of `type("...")`; `s""` does not interpolate `{}` tokens. | Either switch to `type("...")`, or restructure the expression so the variable participates in evaluation. |
| Addon wrapper content silently ignored. | `import {language}` omitted before the wrapper. | Add the corresponding `import` statement above the wrapper. |
| Multi-line addon code fails to execute. | Wrapper spacing rule violated (no newline after opening `"""` or before closing `"""`). | Insert the mandatory newlines per §6.3. |
| `Del(...)` or `From ... && Run` does nothing. | `&& Run` flag omitted. | Append `&& Run` to the command. |
| `Search(...) && del` deletes nothing. | Using `&& Run` instead of `&& del` (the two commands use different execution triggers). | Use `&& del` for `Search`; use `&& Run` for `Del` and `From`. |
| File created with unexpected name (e.g., `My_New_File`). | Space-to-underscore processing (§2.7) silently renamed the file. | Either accept the sanitized name, or run with `pidon run --no-space-process`. |
| `edit.db(...)` produces no change. | `rechange("...")` clause omitted. | Always pair `edit.db({name});` with `rechange("{new_content}")`. |
| `Make` writes no file. | Content not wrapped in `f"..."`. | Use `f"{content}"` for the `Content:` payload. |
| Auto-correction orange text appears unexpectedly. | Silent auto-correction engine is active and silently rewriting broken code. | Place `{dont fix}` on the first line to expose the real errors. |
| `from.code(Define {name})` returns empty string. | The function `{name}` was never declared with `Define`. | Declare the function earlier in the script before fetching its source. |
| `/loop/` returns undefined outside a loop body. | `/loop/` was used outside any `while`/`for`/`repeat`/`to{}` block. | Move the `{var} = /loop/` assignment inside a loop body. |
| `store{}` saves literal string instead of variable value. | Used `"variable_name"` (quotes) instead of `{variable_name}` (curly braces). | Replace quotes with curly braces: `store{({variable_name})}`. |
| `cache.item()` fails to find file. | Used `"filename"` literal when a variable was intended. | Use `cache.item({filename_variable})` to pass a variable's value. |
| JavaScript/TypeScript/C/React wrapper not recognized. | Missing `import SharkTank` or using wrong wrapper name. | Ensure `import SharkTank` is at the top and wrapper matches: `javascript"""..."""`, `typescript"""..."""`, `c"""..."""`, `react"""..."""`. |
| Runtime error when using bundled SharkTank language (e.g., JS). | Host does not have the required runtime installed. | Run `pidon vm list-runtimes` to check; install the missing runtime or use `import SharkTank.core` to exclude it. |
| `pidon build` produces a `.pbc` but it fails on target machine. | Target host missing a required runtime or PVM version mismatch. | Use `pidon vm list-runtimes` and `pidon version` on target to verify; ensure runtime manifest matches. |
| `pidon run --strict` rejects script. | Unwrapped native PIDON code in an addon-active script. | Wrap all native PIDON code in `pidon"""..."""` blocks or remove `--strict`. |
| `Def` command in SharkTank routes not recognized. | Using `Define` instead of `Def` for route definition. | Use `Def @routeName:` with a colon and terminate with `stop`. |
| SharkTank routes not executing when using `run`. | Using `Define` instead of `run`. | Use `run` to activate stored routes. |

### 7.4 Best Practices for Production Scripts

1. **Always begin with `{dont fix}`** in production to surface real errors instead of silently patching them.
2. **Pair `{stop on error} = (/error=stop/)`** with `{dont fix}` for fail-fast behavior.
3. **Use `{verbose} = /verbose output/`** during integration testing to observe engine internals.
4. **Periodically snapshot execution state** with `{debug} = (/fetch --{N} commands/)` for audit logs.
5. **After any error**, immediately call `fetch {error} = type("/last_error/")` to capture details before they are overwritten.
6. **Use curly braces for variables** in `store{}`, `cache.item()`, and every other function. Never use quotes when you mean a variable reference.
7. **Validate runtime availability** on target hosts with `pidon vm list-runtimes` before deploying a `.pbc` that uses addons.
8. **Version your `.pbc` artifacts** and keep source in version control; `pidon build` overwrites silently.

### 7.5 Frequently Asked Questions

**Q: What is the difference between `db`, `ls`, and `store{}`?**
A: `db` is persistent on-disk storage accessed through PIDON's database API. `ls` is volatile local storage cleared when the PVM session ends. `store{}` (SharkTank) writes JSON files to `.pidon/storage/` and survives restarts, providing a simpler key-value persistence without the database API overhead. Choose based on lifetime and access pattern.

**Q: Can I use multiple languages in one script?**
A: Yes. Import each language, then use its wrapper. The shared variable scope allows seamless data transfer between languages. Ensure each language's runtime is installed on the host (check with `pidon vm list-runtimes`).

**Q: How do I deploy a PIDON script to production?**
A: Compile with `pidon build --obfuscate --minify` for distribution. Copy the `.pbc` file and any environment files to the target host. Ensure the PVM and required runtimes are installed. Execute with `pidon run app.pbc`. See §10.7 for detailed patterns.

**Q: Why does my script sometimes correct errors silently?**
A: PIDON has a silent auto-correction engine that attempts to fix common mistakes (like misspelled keywords). For production, disable it by placing `{dont fix}` on the first line, or use `pidon dev --raw` during development.

**Q: Can I use PIDON for commercial projects?**
A: Yes, PIDON is designed for professional use. The `.pbc` compilation supports obfuscation and minification to protect proprietary logic. Always check system requirements and runtime availability on target hosts.

**Q: How do I debug a compiled `.pbc` file?**
A: Use `pidon inspect` to view the instruction stream, and `pidon debug` to step through execution. For best results, debug against a non-obfuscated build.

**Q: What are the system requirements?**
A: See §11. Minimum: 2 GB RAM, 1 GB free disk, dual-core CPU. Recommended: 8+ GB RAM, 10+ GB disk, quad-core. Python, Lua, and Go runtimes are lightweight; Rust adds compilation overhead; SharkTank bundled languages (JavaScript, TypeScript, C, React) may require additional dependencies.

**Q: Is the keylogger feature legal?**
A: The keylogger (`import keylogger`) requires explicit user consent and must comply with local privacy laws. It is intended for legitimate uses such as accessibility tools, automation testing, and authorized security research. Never use it for malicious purposes.

**Q: How do I include only some SharkTank features?**
A: Use selective imports like `import SharkTank.core` to get only PIDON-level SharkTank features without bundled language runtimes. See §8.15 for the full table.

**Q: What is the correct keyword to define SharkTank routes?**
A: Use `Def @routeName:` (with a colon) to define a route, followed by the route code, and terminate with `stop`. To activate stored routes, use `run`.

---

## 8. SharkTank Extension

The **SharkTank** extension is an addon module that extends PIDON with 30+ additional syntax features via a single import. It is designed to provide rapid development utilities such as routes, persistent storage, caching, and more, while maintaining PIDON's core Anchor model. SharkTank features are safe for all ages and work environments when used appropriately; the input monitoring feature requires explicit consent and legal compliance.

### 8.1 Overview and Import

To activate SharkTank features, add the following at the top of your PIDON script:

```pidon
import SharkTank
```

**Default Bundled Imports:** The standard `import SharkTank` includes the following addon runtimes automatically:

- `import javascript` — JavaScript runtime for web scripting
- `import typescript` — TypeScript runtime for type-safe web development
- `import react` — React runtime for UI component development
- `import c` — C runtime for systems programming

**Security-Sensitive Features (Separate Import Required):**
- `import keylogger` — Input monitoring (requires user consent). This module is not included by default; it must be imported explicitly.

> **Note — Configurable Bundling**
> SharkTank's bundled imports can be customized. See §8.15 for details on selective importing.

### 8.2 Range Loops

**Syntax:**
```pidon
to{
    2-500  // Iterates from 2 to 500
}
```

Specify any numeric range (e.g., `9-999`, `1-100`). Similar to Python's `range()` function for number-based iterations. This loop replaces the need for a counter variable when iterating a fixed numeric range.

**Example:**
```pidon
import SharkTank

to{
    1-5
}
type("Loop complete")
stop
```

**With iteration counter:**
```pidon
import SharkTank

to{
    1-3
}
    {current} = /loop/
    type("Iteration {current}")
stop
```

### 8.3 Lists and Data Access

**Syntax:**
```pidon
{x} = [x, x2, x3]
```

Variables can store lists with comma-separated values. Access list items using:

- `from {x} col(2)` — Returns the second element (x2)
- `from {x} col(1)` — Returns the first element (x1)

**Example:**
```pidon
import SharkTank

{fruits} = ["apple", "banana", "cherry"]
type(from {fruits} col(2))  // Outputs: banana
stop
```

**Storing lists with `store{}`:**
```pidon
import SharkTank

{items} = ["one", "two", "three"]

store{
    ({items})    // Stores the list VALUE, not the literal "items"
}

{retrieved} = location(store)
type({retrieved})
stop
```

### 8.4 Input Storage

**Syntax:**
```pidon
{x} = last_input
```

Stores the most recent input. For multiple inputs, use numbered variants:

- `last_input2`
- `last_input3`

**Example:**
```pidon
import SharkTank

type("Enter your name:")
Fetch response = input(text)
{name} = last_input
type("Hello, {name}!")

type("Enter your age:")
Fetch response2 = input(text)
{age} = last_input2
type("You are {age} years old.")

stop
```

### 8.5 Containers

**Syntax:**
```pidon
Contain{
    // Variables, inputs, or any code
    // Isolates code execution for testing
    // Prevents system damage from experimental code
}
```

Containers isolate code execution, providing a safe sandbox for testing. Multiple containers are numbered sequentially: `container`, `container1`, `container2`, etc.

**Example:**
```pidon
import SharkTank

Contain{
    {x} = 10
    {y} = 20
    type("Inside container, sum = {x} + {y}")
}
type("Outside container")
stop
```

**With error handling:**
```pidon
import SharkTank

Contain{
    // Risky operation
    throw error("Something went wrong inside container")
}

type("Container handled the error safely.")
stop
```

> **Note:** The `Contain{}` block is self-contained and does not require a terminating `stop`; the closing brace marks its end.

### 8.6 Error Handling (Extended)

In addition to PIDON's native error handling (§7), SharkTank provides:

- `throw error("x")` — Throws a custom error message to the terminal. This is a SharkTank-specific command.
- `return("{value}")` — Returns a specified value from the current SharkTank scope. It does not terminate the entire script; it only exits the immediate block or function where it is used.

**Example:**
```pidon
import SharkTank

to{
    1-3
}
throw error("Something went wrong")
return("Failed after 3 attempts")
```

**Complete workflow:**
```pidon
import SharkTank

type("Starting risky operation...")

Contain{
    {result} = 10 / 0   // This would cause an error
}

throw error("Division by zero detected")
return("Error handled gracefully")

type("Script recovered from error.")
stop
```

### 8.7 Command Execution

Execute commands in various shell environments:

```pidon
cmd(true) command("dir")
terminal(true) command("ls")
powershell(true) command("Get-Process")
git(true) command("status")
```

The boolean parameter controls output visibility: `true` shows output in the terminal, `false` suppresses it. Commands are executed in the specified shell environment. Command strings can include `{variable}` interpolation; use curly braces to reference PIDON variables.

**Example:**
```pidon
import SharkTank

cmd(true) command("dir")
store{
    ("directoryList")
}
return("Directory contents stored")
```

**With variable command:**
```pidon
import SharkTank

{dir_to_list} = "/home/user/documents"
terminal(true) command("ls -la {dir_to_list}")
stop
```

### 8.8 Time Function

**Syntax:**
```pidon
time()
```

Returns the current time in your local timezone. Return format: ISO 8601 string (e.g., `"2026-08-15T11:33:02-04:00"`).

**Example:**
```pidon
import SharkTank

{currentTime} = time()
type("Current time: {currentTime}")

// Store timestamp
store{
    ({currentTime})
}

type("Timestamp stored.")
stop
```

### 8.9 Persistent Storage (`store{}`)

**Syntax:**
```pidon
store{"data"}
```

Stores data persistently to disk in the `.pidon/storage/` directory.

- **Storage Location:** `.pidon/storage/store.json`
- **Format:** JSON
- **Persistence:** Survives script restarts
- **Scope:** Per-project

**Retrieval:**
```pidon
location(store)
```

Multiple stores are named sequentially: `store`, `store1`, `store2`, etc., mapping to `store.json`, `store1.json`, `store2.json`.

> **Critical Rule — Curly Braces for Variables**
> To store a variable's **value**, use curly braces: `store{({variable_name})}`.
> To store a literal string, use quotes: `store{("literal_text")}`.
> Never confuse the two.

**Example — Storing literal string:**
```pidon
import SharkTank

store{
    ("userData")    // Stores the literal text "userData"
}
type("Literal stored")
stop
```

**Example — Storing variable value:**
```pidon
import SharkTank

{username} = "Alice"
{age} = 30

store{
    ({username}, {age})    // Stores "Alice" and 30
}

type("Variable values stored")
stop
```

**Example — Multiple stores with variables:**
```pidon
import SharkTank

{config1} = "theme=dark"
{config2} = "language=en"
{config3} = "timezone=UTC"

store{
    ({config1})
}

store1{
    ({config2})
}

store2{
    ({config3})
}

type("Three stores created with variable values")
stop
```

**Example — Retrieve and verify:**
```pidon
import SharkTank

{data} = location(store)
type("Retrieved: {data}")

{stored} = location(store)
type("Stored data: {stored}")

stop
```

### 8.10 Input Monitoring (Keylogger)

**⚠️ SECURITY NOTICE: This function captures keyboard input and requires explicit user consent.**

**Requirements:**
- Must import separately: `import keylogger`
- User must approve security prompt (press 1 to confirm)
- Works without warning when security is explicitly disabled in PIDON IDE/CLI settings

**Modes:**
- `monitor_read(word"")` — Captures on word boundaries (spaces)
- `monitor_read(letter"")` — Captures every keystroke

**Legitimate Use Cases:**
- Automation testing
- Accessibility tools
- Security research (authorized only)

**Legal Notice:** Obtain explicit user consent and comply with local privacy laws. This feature should never be used for malicious purposes.

**Example:**
```pidon
import keylogger

type("Monitoring will begin after consent...")
monitor_read(word"")
store{
    ("keystrokes")
}
type("Keystrokes captured and stored.")
stop
```

### 8.11 Routes

Routes are named execution points that can be defined, stored, and activated. This is a key feature of SharkTank for event handling, callbacks, and deferred execution patterns.

**Syntax:**

- `Def @routeName:` — Declares a route with a name and code block. The colon is required. Terminate the route definition with `stop`.
- `route[] = @routeName` — Stores a route in an array.
- `run` — Activates all stored routes.

**Use Cases:**
- Event handlers
- Callback systems
- Deferred execution

**Route Arrays:** `route[]`, `route1[]`, `route2[]` store route variables. Multiple route arrays are numbered sequentially.

**Example — Basic route definition and activation:**

```pidon
import SharkTank

Def @homepage:
    type("Welcome to the homepage!")
stop

Def @dashboard:
    type("Dashboard view loaded.")
stop

route[] = @homepage
route1[] = @dashboard

run  // Activates all stored routes
```

**Example — Route with error handling and retry logic:**

```pidon
import SharkTank

Def @userLogin:
    type("Attempting login...")
    // Simulated login logic
    {login_success} = false
    if {login_success} == false then
        throw error("Login failed")
    else
        type("Login successful!")
    end
stop

route[] = @userLogin

to{
    1-3  // Retry up to 3 times
}

// This code executes after the route is activated
type("Retry count: /loop/")

run

type("Route system complete.")
stop
```

**Example — Routes stored in multiple arrays:**

```pidon
import SharkTank

Def @route1:
    type("Route 1 executing")
stop

Def @route2:
    type("Route 2 executing")
stop

Def @route3:
    type("Route 3 executing")
stop

route[] = @route1
route1[] = @route2
route2[] = @route3

run

type("All routes executed.")
stop
```

**Example — Routes with spin:**

```pidon
import SharkTank

Def @spinRoute:
    type("Spinning...")
stop

route[] = @spinRoute

spin(5){
    route[]
}

run
```

> **Important:** The `Def` keyword in SharkTank defines a route, similar to how functions are defined in other languages. Each route definition must end with `stop`. The `run` keyword activates all stored routes, causing them to execute in sequence. This separation between definition and activation gives developers fine-grained control over when and how route code runs, making routes useful for event handlers, callback systems, and deferred execution patterns.

### 8.12 Cache

**Syntax:**
```pidon
cache.item("filename.txt")
```

Caches file contents in memory for faster repeated access.

**Behavior:**
- First call: Reads from disk, stores in memory
- Subsequent calls: Returns from memory (faster)
- Cache cleared: On script exit

> **Critical Rule — Curly Braces for Variables**
> Use `cache.item({filename_variable})` to pass a variable's value.
> Use `cache.item("literal_filename.txt")` for a literal filename.

**Example — Literal filename:**
```pidon
import SharkTank

cache.item("data.csv")
type("File cached")
stop
```

**Example — Variable filename:**
```pidon
import SharkTank

{file} = "data.csv"
cache.item({file})
type("File cached from variable")
stop
```

**Example — Multiple files:**
```pidon
import SharkTank

cache.item("config.json")
cache.item("data.csv")
cache.item("users.json")

type("Three files cached")
stop
```

**Example — Loop caching:**
```pidon
import SharkTank

to{
    1-5
}
    {current} = /loop/
    cache.item("file_{current}.txt")
stop

type("Five files cached")
stop
```

### 8.13 Spin Function

**Syntax:**
```pidon
spin(10){
    [variable name or code block]
}
```

Executes the specified variable or code block rapidly for the given number of iterations. The argument inside `spin()` is the number of iterations. The braces contain the code to execute.

**Example:**
```pidon
import SharkTank

{myVariable} = "data"
spin(10){
    type("{myVariable}")
}
type("Spun 10 times")
stop
```

**With nested spin:**
```pidon
import SharkTank

spin(5){
    spin(10){
        type("Nested iteration")
    }
}
type("Nested spin complete: 50 iterations")
stop
```

**With time tracking:**
```pidon
import SharkTank

{start} = time()
spin(50){
    {operation}
}
{end} = time()

type("Operation started at: {start}")
type("Operation ended at: {end}")
stop
```

### 8.14 Bundled Addon Imports (Complete Documentation)

SharkTank's default `import SharkTank` includes four additional language runtimes. This section provides complete documentation for each.

#### 8.14.1 JavaScript (`javascript"""..."""`)

**Import:** Included with `import SharkTank` by default.

**Wrapper Syntax:**
```pidon
javascript"""
// JavaScript code here
"""
```

**Single-line example:**
```pidon
javascript"""console.log('Hello from JavaScript');"""
```

**Multi-line example:**
```pidon
javascript"""
const data = { user: 'Alice', score: 95 };
console.log(data.user);
console.log(`Score: ${data.score}`);
"""
```

**Variable Injection:**
```pidon
{name} = "Alice"
javascript"""
console.log('Hello, {name}');
"""
```

**String Rules:** Use single quotes for strings inside the wrapper to avoid conflicts with the triple-quote delimiter. Template literals (backticks) work natively.

**Supported Features:** All standard JavaScript (ES6+), including arrow functions, destructuring, spread operators, promises, async/await, and array/object methods.

#### 8.14.2 TypeScript (`typescript"""..."""`)

**Import:** Included with `import SharkTank` by default.

**Wrapper Syntax:**
```pidon
typescript"""
// TypeScript code here
"""
```

**Single-line example:**
```pidon
typescript"""const x: number = 42; console.log(x);"""
```

**Multi-line example:**
```pidon
typescript"""
interface User {
    name: string;
    age: number;
}

const user: User = { name: 'Alice', age: 30 };
console.log(user.name);
"""
```

**Variable Injection:**
```pidon
{user} = "Bob"
typescript"""
const userName: string = '{user}';
console.log(`User: ${userName}`);
"""
```

**String Rules:** Use single quotes for string literals. Type annotations use standard TypeScript syntax.

**Supported Features:** All TypeScript features including interfaces, generics, enums, union types, and decorators. Type checking occurs at compile time within the wrapper.

#### 8.14.3 C (`c"""..."""`)

**Import:** Included with `import SharkTank` by default.

**Wrapper Syntax:**
```pidon
c"""
// C code here
"""
```

**Single-line example:**
```pidon
c"""printf("Hello from C\n");"""
```

**Multi-line example:**
```pidon
c"""
#include <stdio.h>

int main() {
    printf("Hello from C\n");
    return 0;
}
"""
```

**Variable Injection:**
```pidon
{value} = "42"
c"""
#include <stdio.h>
int main() {
    printf("Value: %s\n", "{value}");
    return 0;
}
"""
```

**String Rules:** Use double quotes for C string literals (standard C syntax). The triple-quote wrapper prevents conflicts.

**Supported Features:** Standard C99/C11 features including pointers, structs, unions, file I/O, and preprocessor directives. The C runtime compiles and executes the wrapped code.

#### 8.14.4 React (`react"""..."""`)

**Import:** Included with `import SharkTank` by default.

**Wrapper Syntax:**
```pidon
react"""
// React code here (supports JSX)
"""
```

**Single-line example:**
```pidon
react"""const element = <h1>Hello</h1>;"""
```

**Multi-line example:**
```pidon
react"""
const App = () => {
    const [count, setCount] = React.useState(0);
    return (
        <button onClick={() => setCount(count + 1)}>
            Clicked {count} times
        </button>
    );
};
"""
```

**Variable Injection:**
```pidon
{title} = "Welcome"
react"""
const element = <h1>{title}</h1>;
"""
```

**String Rules:** JSX syntax works natively inside the wrapper. Use single quotes for JavaScript string literals within JSX expressions.

**Supported Features:** React hooks, functional components, class components, JSX, and React ecosystem libraries. Requires React runtime on the host.

### 8.15 Configuring SharkTank Imports

SharkTank supports **selective importing** to include only the runtimes you need. This reduces memory footprint and startup time for scripts that don't use all bundled languages.

#### 8.15.1 Default Import (All Bundled Runtimes)

```pidon
import SharkTank
// Includes: javascript, typescript, react, C
```

#### 8.15.2 Selective Imports

```pidon
// Import only JavaScript and C
import SharkTank.javascript
import SharkTank.c

// Import only TypeScript
import SharkTank.typescript

// Import only React
import SharkTank.react
```

#### 8.15.3 Core-Only Import (No Bundled Runtimes)

```pidon
import SharkTank.core
// Includes only: range loops, lists, containers, storage, routes, cache, spin, time, commands
// Excludes: javascript, typescript, react, C
```

#### 8.15.4 Combining Selective Imports

```pidon
// Import core features plus JavaScript and C
import SharkTank.core
import SharkTank.javascript
import SharkTank.c

// Use features normally
javascript"""console.log('JS works');"""
c"""printf("C works\n");"""
```

#### 8.15.5 Import Configuration Table

| Import Statement | Includes |
|-----------------|----------|
| `import SharkTank` | Core + JavaScript + TypeScript + React + C |
| `import SharkTank.core` | Core only (no bundled languages) |
| `import SharkTank.javascript` | Core + JavaScript |
| `import SharkTank.typescript` | Core + TypeScript |
| `import SharkTank.react` | Core + React |
| `import SharkTank.c` | Core + C |
| `import SharkTank.javascript; import SharkTank.c` | Core + JavaScript + C (any combination) |

> **Performance Note**
> Selective imports reduce memory usage and startup time. Use `import SharkTank.core` for scripts that only need SharkTank's PIDON-level features (storage, loops, routes, cache, etc.) without embedded language runtimes.

---

## 9. The CLI Surface and PVM Overview

PIDON uses the **Pidon Virtual Machine (PVM)**, a cross-platform runtime that executes compiled Pidon bytecode (`.pbc`). The deployment pipeline separates authoring from execution so that source files never need to be present on production hosts.

This section provides a consolidated reference for every CLI verb in the PIDON toolchain. Detailed operational guidance appears in §10; this section is a quick-lookup catalog.

### 9.1 Deployment Flow

```text
app.pidon (Human-readable source)
    │
    ▼
Pidon Compiler
    │
    ▼
app.pbc (Portable Pidon Bytecode)
    │
    ▼
PVM Execution (Windows • Linux • macOS • BSD • Docker • Servers)
```

The compiler converts the human-readable `.pidon` source into a portable instruction stream. The PVM on the target platform reads the `.pbc`, resolves any required addon runtimes (loading them lazily as needed), and executes the program. Because the bytecode is platform-independent, the same `.pbc` artifact can be deployed to a Windows laptop, a Linux server, and a Docker container without recompilation.

### 9.2 Development Mode

Development Mode provides live-reloading execution of `.pidon` source files, with optional flags for bypassing safety mechanisms and exposing engine internals.

| Command | Purpose |
|---------|---------|
| `pidon dev [file.pidon]` | Starts live-reloading Development Mode. |
| `pidon dev --raw [file.pidon]` | Bypasses the silent error-handling engine. Equivalent to setting `{dont fix}` globally from the CLI. |
| `pidon dev --verbose [file.pidon]` | Starts Dev Mode with internal PVM logging enabled. |
| `pidon dev --port [port number] [file.pidon]` | Opens a local web socket that streams CLI logs to a browser dashboard. |
| `pidon dev --inject [file.pidon]` | Allows typing PIDON variables directly into the terminal to inject them into the live PVM. Useful for interactive debugging of state. |
| `pidon dev --catch-all [file.pidon]` | Forces all errors into a silent `error.log` file instead of emitting them to the terminal. |

### 9.3 Direct Addon Execution

The `exec` family of commands runs raw addon code through the PVM without requiring a `.pidon` wrapper. Useful for one-off language snippets.

| Command | Purpose |
|---------|---------|
| `pidon exec python "[code]"` | Executes raw Python code via the PVM. |
| `pidon exec rust "[code]"` | Executes raw Rust code via the PVM. |
| `pidon exec lua "[code]"` | Executes raw Lua code via the PVM. |
| `pidon exec golang "[code]"` | Executes raw Go code via the PVM. |
| `pidon exec javascript "[code]"` | Executes raw JavaScript code via the PVM (requires SharkTank). |
| `pidon exec typescript "[code]"` | Executes raw TypeScript code via the PVM (requires SharkTank). |
| `pidon exec c "[code]"` | Executes raw C code via the PVM (requires SharkTank). |

### 9.4 Building and Running `.pbc` Artifacts

The `build` family converts source into bytecode; the `run` family executes the result. Flags on both families are independent and may be combined.

| Command | Purpose |
|---------|---------|
| `pidon build [file.pidon]` | Compiles source code into `.pbc` bytecode. |
| `pidon build --obfuscate [file.pidon]` | Scrambles internal variable names and string mappings during compilation. Useful for distributing proprietary scripts where the source should not be trivially recoverable. See §10.3. |
| `pidon build --minify [file.pidon]` | Strips comments and excess whitespace before compiling. Produces a smaller `.pbc` artifact. See §10.3. |
| `pidon build --obfuscate --minify [file.pidon]` | Combines both transformations; recommended default for production distribution builds. |
| `pidon run [file.pbc]` | Executes compiled Pidon Bytecode. |
| `pidon [file.pbc]` | Shorthand command to execute compiled bytecode; equivalent to `pidon run`. |
| `pidon run --force-python [file.pbc]` | Prioritizes Python's memory manager and garbage collector for the duration of the run. See §10.6. |
| `pidon run --no-space-process [file.pbc]` | Disables the automatic `" "` to `"_"` space processing described in §2.7. File names and identifiers retain their original spaces. See §10.6. |
| `pidon run --strict [file.pbc]` | Forces the requirement of `pidon"""..."""` wrappers for any native PIDON code in a script that also imports addons. Under this flag, unwrapped PIDON code in an addon-active script is rejected at parse time. See §10.6. |

> **Warning — Silent Overwrites**
> `pidon build` overwrites any existing `.pbc` with the same base name without confirmation. When iterating on a build, either version your artifacts (e.g., `app.v1.pbc`, `app.v2.pbc`) by renaming the source file, or maintain a backup of the previous `.pbc` before rebuilding.

### 9.5 Bytecode Inspection and Debugging

| Command | Purpose |
|---------|---------|
| `pidon inspect [file.pbc]` | Prints a human-readable map of what the PVM will execute. Useful for verifying that a compiled bytecode matches expectations. See §10.4. |
| `pidon debug [file.pbc]` | Runs bytecode with a step-by-step debugger. Press **Enter** to advance one instruction at a time. See §10.5. |
| `pidon unpack [file.pbc] --to [folder name]` | Extracts any bundled files, databases, or local storage that were embedded during compilation. Useful for reverse-engineering a deployed artifact's bundled resources. See §10.8. |

### 9.6 PVM Management

| Command | Purpose |
|---------|---------|
| `pidon vm list-runtimes` | Outputs which addon languages are currently installed and active on the host. Authoritative source of truth for runtime availability. |
| `pidon vm flush` | Wipes the PVM's temporary runtime cache. Useful when addon behavior appears stale or corrupted after an upgrade. See §10.9. |
| `pidon vm kill` | Force-kills any `.pbc` file or `pidon dev` session that is still running in the background. See §10.9. |
| `pidon env load [file.env]` | Pre-loads an environment file into the PVM's global memory before any script runs. See §10.9. |
| `pidon version` | Displays the current PVM version and the versions of all attached runtimes. See §10.9. |

> **Workflow — Pre-Build Source Validation**
> 1. `pidon dev --raw [file.pidon]` — surface any auto-corrected errors.
> 2. Fix all reported issues in the source.
> 3. `pidon build [file.pidon]` — produce a clean `.pbc`.
> 4. `pidon inspect [file.pbc]` — verify the compiled artifact.

### 9.7 Database and Local Storage CLI

The `db` and `ls` CLI families mirror the in-script APIs of §3 and provide command-line management of persistent and volatile state.

| Command | Purpose |
|---------|---------|
| `pidon db view [db name]` | Prints the contents of a database to the terminal. |
| `pidon db wipe [db name]` | Permanently deletes a database from the command line. |
| `pidon ls view [ls name]` | Prints the contents of a local storage variable. |
| `pidon ls clear` | Wipes all active local storage variables for the current user environment. |

> **Alternative Paths — Script Versus CLI**
> Any operation available via the `pidon db` and `pidon ls` CLI families can also be performed in-script via the `db`/`ls` commands of §3. Use the CLI for one-off inspection or cleanup; use the in-script APIs for automation within a `.pidon` program.

---

## 10. Bytecode and Deployment

This section covers the full deployment lifecycle of a PIDON artifact, from the structural details of the `.pbc` format through cross-platform deployment patterns and PVM lifecycle management. These topics are optional for authors who only run scripts in Development Mode, but become essential once a script needs to be distributed, audited, or run in production.

### 10.1 The `.pbc` Format

The `.pbc` file is the central artifact of PIDON's deployment model. It is a portable, platform-independent bytecode file produced by the PIDON compiler from human-readable `.pidon` source.

**Three-Tier Execution Model:**

| Tier | Artifact | Producer | Consumer |
|------|----------|----------|----------|
| Authoring | `app.pidon` | Developer | Pidon compiler |
| Compilation | `app.pbc` | `pidon build` | PVM |
| Execution | (in-memory) | PVM | Operating system |

Only the `.pbc` artifact needs to be present on the target host; neither the `.pidon` source nor the PIDON compiler is required at runtime.

**Why Bytecode Instead of Source Distribution:**
1. **Source concealment** – original variable names, comments, and layout are not present in human-readable form.
2. **Parse-cost elimination** – a `.pbc` file skips lexical analysis and parsing, reducing cold-start latency.
3. **Distribution uniformity** – a single `.pbc` runs on any PVM-equipped host.
4. **Bundled resource integrity** – databases, local-storage snapshots, and embedded files travel with the artifact.

**What a `.pbc` File Contains:**
- Instruction stream
- Symbol table (subject to `--obfuscate` scrambling)
- Bundled resources (statically determinable `db`, `ls`, or `Make` content)
- Runtime manifest (list of addon languages required, including SharkTank bundled imports)

> **Architectural Note — Lazy Runtime Resolution**
> The `.pbc` does **not** embed the Python, Lua, Rust, Go, JavaScript, TypeScript, C, or React runtimes themselves. It records only the intent to use them. When the PVM executes a `.pbc` on a host that lacks a required runtime, the runtime must be installed on that host or made available via the PVM's runtime registry. Use `pidon vm list-runtimes` to verify availability before deployment.

### 10.2 Compilation Pipeline

```text
app.pidon
    │
    ▼
[1] Lexical analysis        — tokenizes source into PIDON tokens
    │
    ▼
[2] Syntactic parsing       — builds AST from tokens
    │
    ▼
[3] Wrapper isolation       — seals addon blocks as raw text payloads
    │
    ▼
[4] Symbol resolution       — maps {variables} to internal identifiers
    │
    ▼
[5] Static bundling         — embeds determinable db/ls/file content
    │
    ▼
[6] Bytecode emission       — writes the .pbc instruction stream
    │
    ▼
app.pbc
```

Stage 3 is where PIDON's Anchor architecture (§6) directly affects compilation: every addon wrapper block is sealed as an opaque text payload. The compiler does not parse the contents; it records only the language tag and the literal text.

**Basic Build Command:**

```bash
pidon build [file.pidon]
```

Produces a `.pbc` artifact in the same directory with the same base name.

**Build Verification:**

```bash
pidon inspect [file.pbc]
pidon version
```

### 10.3 Build-Time Flags

#### `--obfuscate`

Scrambles internal variable names and string mappings. After obfuscation, the symbol table contains opaque tokens instead of recognizable identifiers.

**When to use:** distributing proprietary scripts, shipping commercial applications, security-sensitive contexts.
**When not to use:** internal tooling, debugging builds.

> **Warning — Obfuscation Is Not Encryption**
> `--obfuscate` raises the effort required to reverse-engineer a `.pbc`, but it does not encrypt the bytecode. A determined analyst with PVM internals knowledge can still recover the original logic.

#### `--minify`

Strips comments and excess whitespace before compilation. Produces a smaller `.pbc` and may load marginally faster.

**When to use:** bandwidth-constrained distribution, resource-constrained targets, final production builds.

> **Warning — Minification Discards Comments**
> All comments are permanently removed. Preserve the original `.pidon` source in version control.

#### Combining Flags

```bash
pidon build --obfuscate --minify [file.pidon]
```

This is the recommended default for production distribution builds.

#### Build-Flag Decision Matrix

| Build target | `--obfuscate` | `--minify` | Rationale |
|--------------|---------------|------------|-----------|
| Local development | No | No | Preserve readability. |
| Internal CI artifact | No | Yes | Strip comments, retain readable symbols. |
| External partner delivery | Yes | Yes | Conceal logic, minimize size. |
| Commercial product release | Yes | Yes | Maximum concealment and minimum footprint. |
| Debugging a field issue | No | No | Match developer's local build exactly. |

### 10.4 Inspecting Compiled Bytecode

```bash
pidon inspect [file.pbc]
```

Prints a human-readable map of the instruction stream, symbol table, runtime manifest, and bundled resource inventory.

**Inspection Workflow:**
1. Immediately after build – confirm expected instructions and symbols.
2. Before deployment – verify runtime manifest matches target host.
3. After field failure – compare inspect output with a freshly rebuilt `.pbc`.

**Detecting Obfuscation:** If the symbol table shows opaque tokens, `--obfuscate` was applied.

**Detecting Missing Runtimes:** The runtime manifest lists all required addons (including SharkTank's bundled imports). Cross-check with `pidon vm list-runtimes`.

### 10.5 Interactive Bytecode Debugging

```bash
pidon debug [file.pbc]
```

Runs bytecode step-by-step, pausing after each instruction until **Enter** is pressed.

**When to use:**
- Logic errors with no error message.
- Tracing unexpected variable values.
- Verifying loop iteration counts.
- Observing addon handoffs (including SharkTank's JavaScript, TypeScript, C, and React wrappers).

**Workflow with Verbose Logging:**
1. Run source under `pidon dev --verbose` to identify approximate anomaly location.
2. Build a non-obfuscated `.pbc`.
3. Run `pidon debug [file.pbc]` and step through instructions.

> **Warning — Debugging Obfuscated Artifacts**
> Obfuscated `.pbc` files will show opaque tokens, making debugging impractical. Always debug against a non-obfuscated build.

### 10.6 Executing `.pbc` with Runtime Overrides

Basic execution:
```bash
pidon run [file.pbc]
# or
pidon [file.pbc]
```

Runtime override flags:

- `--force-python` – Prioritizes Python's memory manager.
- `--no-space-process` – Disables space-to-underscore conversion (§2.7).
- `--strict` – Requires `pidon"""..."""` wrappers for native PIDON code when addons are imported.

Flags may be combined:
```bash
pidon run --force-python --no-space-process --strict [file.pbc]
```

### 10.7 Cross-Platform Deployment Patterns

**Pattern A: Direct Host Deployment**
```bash
# Build host
pidon build --obfuscate --minify app.pidon
scp app.pbc user@target-host:/opt/app/

# Target host
pidon vm list-runtimes
pidon env load production.env
pidon run /opt/app/app.pbc
```

**Pattern B: Containerized Deployment**
```dockerfile
FROM pidon/pvm:latest
COPY app.pbc /app/app.pbc
COPY production.env /app/production.env
WORKDIR /app
RUN pidon vm list-runtimes
CMD ["pidon", "run", "/app/app.pbc"]
```

**Pattern C: Cloud Function Deployment**
```bash
pidon build --obfuscate --minify app.pidon
pidon inspect app.pbc > app.inspect.txt
# Upload both files to the cloud provider
```

**Pattern D: Embedded Appliance Deployment**
```bash
pidon build --minify app.pidon
pidon unpack app.pbc --to /tmp/verify
# Package app.pbc into firmware
```

**Deployment Verification Checklist:**
1. Compatible PVM version on target.
2. Required runtimes installed (via `pidon vm list-runtimes`).
3. Environment preloading succeeds (if needed).
4. Smoke-test execution completes without runtime-missing errors.
5. Bundled resources are accessible (verify with `pidon unpack`).

### 10.8 Bundled Resources and Unpack

**What gets bundled:** statically determinable `let db`, `let ls`, `Make` declarations, and SharkTank `store{}` data with literal content.

**Unpack command:**
```bash
pidon unpack [file.pbc] --to [folder name]
```

Extracts all bundled resources into the target folder for verification or forensics.

> **Note:** Unpack does not execute the `.pbc`; it only extracts statically embedded content.

### 10.9 PVM Lifecycle and Operations

- `pidon vm list-runtimes` – List installed addon runtimes (including SharkTank languages).
- `pidon vm flush` – Clear runtime cache (forces cold start on next execution).
- `pidon vm kill` – Force-kill hung `.pbc` or `dev` sessions.
- `pidon env load [file.env]` – Load environment variables into global memory.
- `pidon version` – Display PVM and runtime versions.
- `pidon db view [db name]`, `pidon db wipe [db name]` – Manage databases.
- `pidon ls view [ls name]`, `pidon ls clear` – Manage local storage.

**End-to-End Deployment Example:** See §13 for a complete reference script and command sequence.

---

## 11. System Requirements and Hardware Specifications

PIDON is designed to be lightweight, but resource usage depends on which addon runtimes are activated and the complexity of the script. The following specifications apply to the PVM and all core addons (Python, Lua, Go, Rust). SharkTank's bundled languages (JavaScript, TypeScript, C, React) may increase requirements; see §11.3.

### 11.1 Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| CPU | Dual-core 1.5 GHz or equivalent |
| RAM | 2 GB (sufficient for small scripts with one addon) |
| Disk | 1 GB free (PVM + one runtime, e.g., Python) |
| OS | Windows 10+, Linux kernel 4.x+, macOS 11+, FreeBSD 12+ |
| Network | Optional (required only for web fetching features) |

### 11.2 Recommended Requirements

| Component | Requirement |
|-----------|-------------|
| CPU | Quad-core 2.5 GHz or higher |
| RAM | 8 GB (allows concurrent execution of multiple addons) |
| Disk | 10 GB free (for all runtimes and temporary build artifacts) |
| OS | Latest stable version of supported OS |
| Network | Broadband for web features and runtime downloads |

### 11.3 Per-Addon Resource Requirements

Resource overhead increases when addon runtimes are loaded. Approximate values (on a standard x86-64 system) are environment-dependent and may vary:

| Addon Runtime | Additional RAM (MB) | Additional Disk (MB) | Notes |
|---------------|---------------------|----------------------|-------|
| Python | 30–50 | 200–500 | Standard CPython |
| Lua | 5–10 | 50–100 | Very lightweight |
| Go | 20–40 | 300–700 | Includes runtime |
| Rust | 10–20 (runtime) + compile temp | 500–1000 (toolchain if compiling) | Rust compilation can require significant temporary space |
| JavaScript (Node.js) | 30–60 | 200–400 | SharkTank bundled |
| TypeScript | 40–80 (includes Node + TS compiler) | 300–500 | SharkTank bundled |
| C | 10–20 (runtime) + compile temp | 200–500 (compiler if compiling) | SharkTank bundled |
| React | 50–100 (includes JS runtime + React) | 300–600 | SharkTank bundled |

> **Note:** Actual usage varies by script complexity. The PVM itself typically consumes 10–20 MB of RAM and 50 MB of disk.

### 11.4 Supported Operating Systems

| OS | Minimum Version | Notes |
|----|-----------------|-------|
| Windows | 10 (64-bit) | MSVC runtime may be required for C/Rust compilation |
| Linux | Kernel 4.0+ (any major distribution) | glibc or musl; 64-bit recommended |
| macOS | 11 Big Sur or later | Intel and Apple Silicon (via Rosetta or native) |
| FreeBSD | 12.0+ | 64-bit |
| Docker | Any host capable of running Linux containers | Official `pidon/pvm` image recommended |

---

## 12. Learning Tips and Tricks

Mastering PIDON is best achieved through a structured approach that leverages its unique Anchor architecture and development tools.

1. **Start with pure PIDON scripts**
   Before importing addons, practice variable declaration, `type()`, loops, and conditionals. This builds a solid foundation in the curly-brace rule and execution flow.

2. **Use Development Mode with `--verbose`**
   ```bash
   pideon dev --verbose my_script.pidon
   ```
   Watch the engine internals to understand how PIDON processes each line, especially during wrapper isolation and variable injection.

3. **Experiment with `pidon inspect` on small scripts**
   Write tiny scripts, compile them, and inspect the bytecode. This reveals how your source maps to instructions and helps you appreciate the compilation pipeline.

4. **Leverage the Anchor for polyglot tasks**
   Start with one addon (e.g., Python) and gradually integrate others. Use variable injection to pass data between languages. The shared variable scope is powerful; experiment with transforming a variable in Python and then using it in Lua.

5. **Enable `{dont fix}` early**
   When learning, place `{dont fix}` at the top of scripts to see errors clearly. Auto-correction can hide mistakes that become habits. Once comfortable, you can remove it for prototyping speed.

6. **Practice the wrapper spacing rule**
   Write both single-line and multi-line addon blocks until the newline requirement becomes second nature. A common beginner mistake is forgetting the newline after the opening `"""` for multi-line code.

7. **Use the debugger on failing `.pbc` files**
   If a compiled script behaves unexpectedly, run `pidon debug [file.pbc]` and step through. Pair with `pidon dev --verbose` to correlate source-level behavior with bytecode execution.

8. **Explore SharkTank features incrementally**
   Start with `store{}` and `time()` (safe and easy), then move to routes and containers. The keylogger feature should only be explored with clear consent and in a legal, controlled environment.

9. **Read the consolidated examples (§13) and adapt them**
   Copy and modify the reference examples to suit your needs. They cover most common patterns.

10. **Understand storage options**
    Experiment with `db`, `ls`, and `store{}` to internalize when each is appropriate. The FAQ (§7.5) provides a quick comparison.

11. **Check system requirements before deploying**
    Use `pidon vm list-runtimes` on the target host to ensure all required runtimes are installed. See §11 for resource guidelines.

12. **Use selective SharkTank imports**
    If you only need a subset of SharkTank features, import selectively (e.g., `import SharkTank.core`) to reduce memory usage.

---

## 13. Consolidated Reference Examples

### 13.1 Basic Variable Injection

```pidon
import python
{my_var} = "Pidon Data"
python"""
print('Received: {my_var}')
"""
type("Finished")
{x} = 1
stop
```

### 13.2 Rust and Go Variable Injection

```pidon
{input} = "Rust"
import rust
rust"""
let data = "{input}";
println!("Got {}", data);
"""
type("Done")
stop
```

```pidon
{greeting} = "Hello"
import golang
golang"""
msg := "{greeting}"
fmt.Println(msg)
"""
type("Done")
stop
```

### 13.3 Polyglot Multi-Runtime Synchronization

```pidon
import python
import lua
{shared_data} = "Polyglot_Success"
type("Anchor initialized with: {shared_data}")
python"""
parsed = '{shared_data}'.replace('_', ' ')
print('Python parsed:', parsed)
"""
lua"""
local t = {status = '{shared_data}'}
for k, v in pairs(t) do print('Lua sees: ' .. v) end
"""
type("All runtimes synchronized successfully.")
stop
```

### 13.4 User Input and Conditional Logic

```pidon
type("Initializing user session...")
Input({username}, Please enter your username:)
Fetch response = input(text)
type("Verifying credentials...")
if {response} == "admin" then
    type("Access granted. Welcome back, {response}.")
else
    type("Guest access granted. Hello, {response}.")
stop
```

### 13.5 Local Storage and Database Lifecycle

```pidon
type("Allocating local storage...")
let ls session_cache = python
{session_cache} = "user_id=99, status=active, theme=dark"
type("Cache populated: {session_cache}")
type("Exporting to permanent database...")
let db permanent_backup = f"{session_cache}"
type("Database created successfully.")
type("Cleaning up volatile memory...")
del ls {session_cache}
type("Session archived and memory cleared.")
stop
```

### 13.6 Database Editing and Clipboard Bridge

```pidon
type("Loading database module...")
let db user_config = f"status=offline, level=1"
type("Initial state: {user_config}")
type("Applying dynamic patch...")
edit.db(user_config); rechange("status=online, level=5")
type("Patch applied successfully.")
warn db(user_config)
copy.clipbord db(user_config)
type("Database modification and clipboard alert sequence finished.")
stop
```

### 13.7 File Deletion Protocol

```pidon
type("Starting targeted deletion protocol...")
{target_folder} = "System"
{target_file} = "temp_logs.txt"
type("Scanning directory: {target_folder}...")
type("File located. Initiating secure erase...")
Del({target_folder}; {target_file}) && Run
type("Verifying deletion...")
type("Operation complete. {target_file} is permanently gone.")
stop
```

### 13.8 Search and Destroy

```pidon
type("Activating autonomous sweeper...")
type("Scanning all mounted drives...")
Search("old_system_backup") && del
type("Sweep complete.")
stop
```

### 13.9 Web Scraping and Report Generation

```pidon
{target_url} = "https://example.com/data"
type("Connecting to: {target_url}...")
fetch network_logs = {target_url}
type("Data captured. Generating local report...")
Make web_report.txt; Content: f"Fetched Logs: {network_logs}"
type("Report saved to web_report.txt.")
stop
```

### 13.10 Meta-Programming Source Dump

```pidon
Define math_logic
    type("Calculating...")
    {x} = 5 + 5
stop

type("Extracting source code from definition...")
{raw_source} = fetch from.code(Define math_logic) str
type("Source acquired. Writing to file...")
Make source_dump.txt; Content: f"{raw_source}"
type("Meta-programming dump complete.")
stop
```

### 13.11 Repeat Loop with Iteration Counter

```pidon
type("Starting batch processor...")
repeat 5 of x
    {rantimes} = /loop/
    type("Processing item {rantimes} of 5...")
stop
type("Batch processing finalized successfully.")
stop
```

### 13.12 While Loop with Conditional Termination

```pidon
{system_active} = true
{count} = 0
type("Starting background listener...")
while {system_active} == true
    {count} = {count} + 1
    type("Listening... tick {count}")
    if {count} == 3 then
        {system_active} = false
stop
type("Listener shut down gracefully.")
stop
```

### 13.13 Cross-Platform File Execution

```pidon
type("Locating external executable...")
From System; && Applications; && Utilities; && helper_tool.exe && Run
type("Execution handoff complete.")
type("Helper tool is now running independently.")
stop
```

### 13.14 Environment Loading and Configuration Pipeline

```pidon
type("Loading deployment environment...")
load env(production.env)
type("Environment variables absorbed.")
type("Initializing local config database...")
let ls app_config = python
{app_config} = "env_loaded=true"
type("Configuration pipeline complete.")
stop
```

### 13.15 Critical Alert Queue

```pidon
{status1} = "Disk Space Low"
{status2} = "Memory Overload"
type("Triggering critical alert queue...")
Warn({status1}, Warning: {status1}!)
Warn({status2}, Fatal: {status2}!)
type("All alerts have been displayed.")
stop
```

### 13.16 File-Name Sanitization

```pidon
{messy_name} = "My New File"
type("Original variable: {messy_name}")
type("Passing through space processing engine...")
Make {messy_name}.txt; Content: f"Data logged"
type("File generated. Check your directory for My_New_File.txt")
stop
```

### 13.17 Debugging with Auto-Correction Disabled

```pidon
{dont fix} = true
type("Forcing error handling engine to stand down...")
If x = faolse then type("hello world) Else: type("Hello World")
type("Fetching execution history...")
{debug} = (/fetch --3 commands/)
type("Debug log captured.")
stop
```

### 13.18 Raw Math Output with `s"..."`

```pidon
{number one} = 7
{number 2} = 35
type(s"the final result is " {number one} + {number 2} ".)")
stop
```

### 13.19 SharkTank Integration Example

```pidon
import SharkTank

type("SharkTank demo starting...")

// Range loop
to{
    1-3
}
type("Range loop done")

// List access
{items} = ["one", "two", "three"]
type(from {items} col(2))  // Output: two

// Persistent storage
store{
    ("demoData")
}
{stored} = location(store)
type("Stored data: {stored}")

// Time
{currentTime} = time()
type("Current time: {currentTime}")

// Route definition and activation
Def @main:
    type("Main route executing")
stop

route[] = @main
run

type("SharkTank demo complete.")
stop
```

### 13.20 Multi-Language with SharkTank

```pidon
import SharkTank
import python

{data} = "Unified"

python"""
print(f'Python: {data}')
"""

javascript"""
console.log('JavaScript: {data}');
"""

typescript"""
const value: string = '{data}';
console.log('TypeScript: ' + value);
"""

c"""
#include <stdio.h>
int main() {
    printf("C: %s\n", "{data}");
    return 0;
}
"""

type("Five languages synchronized.")
stop
```

---

## 14. Operational Runbook Summary

The following runbook consolidates the operational commands into the order in which they are typically invoked across the lifecycle of a `.pbc` artifact.

| Lifecycle Phase | Command | Purpose |
|-----------------|---------|---------|
| Source validation | `pidon dev --raw [file.pidon]` | Expose auto-corrected errors before build. |
| Source observation | `pidon dev --verbose [file.pidon]` | Observe engine internals during development. |
| Build (production) | `pidon build --obfuscate --minify [file.pidon]` | Produce compact, concealed `.pbc`. |
| Build (debug) | `pidon build [file.pidon]` | Produce readable `.pbc` for inspection. |
| Artifact inspection | `pidon inspect [file.pbc]` | Verify instruction stream and runtime manifest. |
| Version recording | `pidon version` | Record PVM and runtime versions for matching. |
| Bundle verification | `pidon unpack [file.pbc] --to [folder]` | Verify bundled db/ls/file resources. |
| Host runtime check | `pidon vm list-runtimes` | Confirm target host has required addon runtimes. |
| Environment preload | `pidon env load [file.env]` | Inject environment variables into PVM global memory. |
| Cache remediation | `pidon vm flush` | Clear stale runtime cache after upgrades. |
| Execution (strict) | `pidon run --strict [file.pbc]` | Execute with strict wrapper discipline. |
| Execution (Python-tuned) | `pidon run --force-python --strict [file.pbc]` | Execute with Python memory priority. |
| Execution (space-preserving) | `pidon run --no-space-process [file.pbc]` | Execute without space-to-underscore conversion. |
| State inspection | `pidon db view [db name]` | Inspect a deployed database. |
| State inspection | `pidon ls view [ls name]` | Inspect a local-storage variable. |
| State reset | `pidon db wipe [db name]` | Permanently delete a database. |
| State reset | `pidon ls clear` | Wipe all local-storage variables. |
| Step debugging | `pidon debug [file.pbc]` | Step through bytecode one instruction at a time. |
| Hung-session recovery | `pidon vm kill` | Force-kill any running `.pbc` or `dev` session. |
| Ad-hoc addon execution | `pidon exec python "[code]"` | Run raw Python via the PVM without a `.pidon` file. |
| Ad-hoc addon execution | `pidon exec lua "[code]"` | Run raw Lua via the PVM. |
| Ad-hoc addon execution | `pidon exec rust "[code]"` | Run raw Rust via the PVM. |
| Ad-hoc addon execution | `pidon exec golang "[code]"` | Run raw Go via the PVM. |
| Ad-hoc addon execution | `pidon exec javascript "[code]"` | Run raw JavaScript via the PVM (requires SharkTank). |
| Ad-hoc addon execution | `pidon exec typescript "[code]"` | Run raw TypeScript via the PVM (requires SharkTank). |
| Ad-hoc addon execution | `pidon exec c "[code]"` | Run raw C via the PVM (requires SharkTank). |

---

## 15. Security Best Practices and Compliance

Security is a critical consideration when developing and deploying PIDON scripts, especially those that handle sensitive data, execute external commands, or use input monitoring features. This section provides guidelines to ensure your PIDON deployments are secure and compliant with relevant regulations.

### 15.1 Handling Sensitive Data

PIDON scripts often manage configuration secrets, API keys, and user data. Follow these principles to protect sensitive information:

- **Never hardcode secrets** in source code. Use environment variables or load them from secure configuration files (e.g., via `load env()`).
- **Use `--obfuscate`** for production builds to make reverse-engineering more difficult, but remember that obfuscation is not encryption.
- **Avoid logging sensitive data** in production. Use `{verbose}` and `{debug}` only during development; disable them in production builds.
- **For database storage (`db`, `ls`, `store{}`)**, consider encrypting values before storage if they contain personally identifiable information (PII) or trade secrets. PIDON does not provide built-in encryption; you can use an addon (e.g., Python's `cryptography`) to encrypt/decrypt data within wrappers.

**Example: Using environment variables for secrets**
```pidon
load env(secrets.env)   // secrets.env contains API_KEY=...
{key} = "API_KEY"       // Variable contains the value from environment
type("API key loaded securely.")
```

### 15.2 Using `--obfuscate` and `--minify`

- **Always use `--obfuscate --minify` for public or partner distributions.** This reduces the risk of intellectual property theft and makes it harder to modify the bytecode maliciously.
- **Keep the original source** in a secure version control system; do not rely on the obfuscated bytecode as the sole record of your logic.
- **Combine with runtime integrity checks** if possible (e.g., verify checksums of `.pbc` files at startup) to detect tampering.

### 15.3 Keylogger Legal and Ethical Considerations

The keylogger feature (`import keylogger`) is a powerful capability that must be used responsibly.

- **Obtain explicit, informed consent** from any user whose keystrokes will be monitored. This is not just a best practice; it is a legal requirement in many jurisdictions.
- **Provide clear notice** of what data is being collected, how long it will be stored, and who will have access.
- **Limit collection scope** to the minimum necessary for your legitimate purpose. Use `monitor_read(word"")` (word boundaries) instead of `monitor_read(letter"")` whenever possible to reduce data capture.
- **Store captured data securely** (e.g., in an encrypted `store{}` or database) and implement a retention policy.
- **Never use the keylogger for malicious purposes** such as stealing passwords, credit card numbers, or other sensitive information without explicit authorization.

PIDON's security prompt (press 1 to confirm) is a safeguard, but it is not a substitute for proper legal and ethical practices. Always consult with legal counsel before deploying keylogger functionality.

### 15.4 Secure Deployment Checklist

- [ ] **Source code** – stored in version control, no secrets hardcoded.
- [ ] **Build** – use `--obfuscate --minify` for production.
- [ ] **Environment** – preload secrets via `pidon env load` or `load env()`.
- [ ] **Runtimes** – ensure only necessary runtimes are installed; disable unused ones.
- [ ] **Permissions** – run PVM with the least privilege necessary (avoid root/admin).
- [ ] **Network** – if using web fetching, validate URLs and sanitize inputs to prevent injection.
- [ ] **Logging** – disable verbose and debug logs in production; use `--catch-all` only for error auditing if needed.
- [ ] **Monitoring** – if using keylogger, implement audit trails and consent mechanisms.

---

## 16. Performance Optimization and Profiling

While PIDON is lightweight, performance can degrade when running large scripts, using multiple addon runtimes, or performing heavy I/O. This section offers optimization strategies.

### 16.1 Lazy Loading and Selective Imports

- **Use `import SharkTank.core`** if you don't need JavaScript, TypeScript, C, or React. This reduces memory and startup time.
- **Import runtimes only when needed** – the PVM loads them lazily, but the `import` statement still reserves resources. For example, if you only use Python, do not import Lua.
- **Combine selective imports** to tailor the environment to your script's exact needs.

### 16.2 Profiling Scripts

PIDON provides built-in tools to measure performance:

- **Use `time()`** to record timestamps before and after critical sections, and calculate elapsed time.
- **Enable verbose mode** (`{verbose} = /verbose output/` or `pidon dev --verbose`) to see operation durations.
- **For addon code**, embed timing logic inside the wrapper (e.g., Python's `time` module).

**Example: Measuring loop performance**
```pidon
{start} = time()
to{
    1-10000
}
{end} = time()
type("Loop took: {end} - {start}")
```

### 16.3 Memory Management with Multiple Runtimes

- **Each loaded runtime consumes memory** (see §11.3). Use selective imports to minimize footprint.
- **When using `store{}`**, avoid storing extremely large JSON blobs; consider using `db` or `ls` with file streaming.
- **Cache frequently accessed files** with `cache.item()` to reduce disk I/O, but be mindful of cache size; it is cleared on script exit.
- **Use `spin()` sparingly** for short bursts; for long-running loops, prefer `to{}` or `repeat` with a delay if needed (though PIDON does not have a built-in sleep; you can use addon code).

### 16.4 Reducing Startup Time

- **Build with `--minify`** to reduce bytecode size and parsing overhead.
- **Preload environment** with `pidon env load` to avoid runtime file reads.
- **If using addons**, ensure they are installed and up-to-date; stale runtimes may cause startup delays due to dependency checks.
- **For rapid iteration**, use `pidon dev` with `--raw` and `--verbose` to catch errors early, but for final deployment, build a single `.pbc`.

---

## 17. Advanced Debugging and Diagnostics

Effective debugging is essential for complex PIDON applications. This section describes advanced techniques to diagnose issues quickly.

### 17.1 Combining `pidon inspect`, `pidon debug`, and Verbose Mode

1. **Inspect the bytecode** to verify the instruction stream and symbol table:
   ```bash
   pideon inspect app.pbc
   ```
2. **Run with verbose mode** to observe execution in detail:
   ```bash
   pideon dev --verbose app.pidon
   ```
3. **If the issue persists**, debug the compiled `.pbc` step by step:
   ```bash
   pideon debug app.pbc
   ```
   Press Enter to advance; watch variables and flow.

### 17.2 Interpreting Error Logs

- The `{debug} = (/fetch --{N} commands/)` variable retrieves the last `N` executed commands. Use this to reconstruct the path to failure.
- `fetch {error} = type("/last_error/")` captures the most recent error message.
- In verbose mode, orange text indicates auto-corrections; this can help identify subtle syntax issues.

### 17.3 Using `--catch-all` and Error Logging

- `pidon dev --catch-all app.pidon` writes all errors (including auto-corrections) to `error.log` in the working directory, suppressing terminal output. This is useful for debugging in headless environments.
- Combine with `{dont fix}` to see raw errors rather than auto-corrected ones.

### 17.4 Remote Debugging via Web Socket

- `pidon dev --port 8080 app.pidon` opens a WebSocket server on port 8080. Connect a browser to `http://localhost:8080` to view live logs and interact with the PVM.
- This is especially useful for debugging scripts that run on remote servers or inside containers.

---

## 18. Integration Patterns and Enterprise Use Cases

PIDON's polyglot capabilities and lightweight footprint make it suitable for a variety of enterprise scenarios.

### 18.1 CI/CD Pipelines

- **Use PIDON as a build orchestration layer** – combine Python for testing, Go for performance-critical steps, and shell commands for deployment.
- **Compile to `.pbc`** and run it in your CI pipeline to ensure consistent execution across environments.
- **Store build artifacts** (e.g., version numbers, timestamps) in `db` or `store{}` for auditing.

**Example CI script:**
```pidon
load env(ci.env)
type("Building project...")
cmd(true) command("make build")
{timestamp} = time()
store{({timestamp})}
type("Build completed at {timestamp}")
```

### 18.2 Microservices Orchestration

- **Run PIDON as a sidecar** to coordinate multiple microservices using `From ... && Run` to invoke REST API clients, database migrations, or health checks.
- **Use SharkTank routes** to define event handlers that trigger service calls.
- **Leverage addon wrappers** to call language-specific client libraries (e.g., Python for requests, Go for concurrency).

### 18.3 Data Processing and ETL

- **Extract data** via web fetching or file I/O.
- **Transform data** using Python or Rust wrappers for heavy computation.
- **Load results** into `db`, `ls`, or `store{}` for further analysis.
- **Schedule batches** using `to{}` or `repeat` loops with time tracking.

**Example ETL pipeline:**
```pidon
fetch raw_data = "https://api.example.com/data"
python"""
import json
data = json.loads('{raw_data}')
# process data
"""
store{({processed_data})}
type("ETL complete.")
```

### 18.4 Cross-Language Automation

- **Automate workflows** that require multiple languages: e.g., use Python for data science, Rust for safety-critical parsing, and JavaScript for UI updates.
- **Inject variables** seamlessly between languages, enabling a truly unified automation script.
- **Compile and distribute** the script as a single `.pbc` to all team members, eliminating language environment inconsistencies.

---

## 19. Troubleshooting Common Runtime and Deployment Issues

This section expands on §7.3 with step-by-step solutions for real-world problems.

### 19.1 Runtime Missing or Version Mismatch

**Symptoms**: `pidon run` fails with "Runtime not found" or "Unsupported version".

**Resolution**:
1. Run `pidon vm list-runtimes` to see installed runtimes.
2. Install the missing runtime (e.g., Node.js for JavaScript, Python for Python).
3. If versions differ, update or use a compatible version.
4. For SharkTank languages, ensure you imported the correct submodule (e.g., `import SharkTank.javascript`).

### 19.2 Bytecode Compatibility

**Symptoms**: `.pbc` built on one OS fails on another (e.g., Windows vs. Linux).

**Resolution**:
- PIDON bytecode is platform-independent, but some bundled resources (e.g., file paths) may be OS-specific. Use variables for paths instead of hardcoding.
- Verify that the PVM version on the target matches or exceeds the build version (`pidon version`).
- If using `From ... && Run` with specific executables, ensure the executable exists on the target OS.

### 19.3 Environment Variable Resolution

**Symptoms**: `load env()` or `pidon env load` does not make variables available.

**Resolution**:
- Check file permissions and path; ensure the file exists and is readable.
- Use `type("$VAR")` inside a wrapper (e.g., Python's `os.environ`) to verify variable presence.
- For `pidon env load`, ensure the command is run before `pidon run`.

### 19.4 File and Directory Permissions

**Symptoms**: `Make`, `Del`, or `store{}` operations fail with permission errors.

**Resolution**:
- Ensure the PVM process has write permissions to the target directory.
- For `store{}`, the `.pidon/storage/` directory must exist and be writable; PIDON creates it automatically if it doesn't exist, but parent directory permissions matter.
- On Linux/macOS, use `chmod` to grant appropriate permissions.

### 19.5 Network and Firewall Issues

**Symptoms**: `fetch` or web scraping times out or fails.

**Resolution**:
- Check network connectivity and firewall rules.
- Verify the URL is reachable; consider using a proxy if needed (not natively supported in PIDON; you can use Python's `requests` with proxies).
- For HTTPS, ensure SSL certificates are trusted; you may need to use Python's `requests` with `verify=False` for testing (not recommended for production).

---

*End of Specification*

---

**Changelog (v1.0):**
- Corrected SharkTank route syntax: replaced `Define` with `Def @routeName:` (with colon) for route definition, and `run` for activation. Added comprehensive examples and clarifications.
- Fixed numerous syntax errors in code examples (missing `stop`, `&& Run`, `f""` usage, curly braces vs. quotes).
- Enhanced consistency by adding warnings about `s""` interpolation, `store{}` variable vs. literal, and `cache.item()` usage.
- Added five new sections (15–19) covering security best practices, performance optimization, advanced debugging, integration patterns, and comprehensive troubleshooting.
- Updated Table of Contents and cross-references to reflect new sections.
- Improved phrasing and corrected typographical errors throughout the document.
- Added clarifications for SharkTank-specific commands (`throw error`, `return`, `Contain{}`, `spin()`).
- Verified all internal references and CLI commands against the documented behavior.
- Clarified that `Contain{}` blocks do not require `stop` as they are self-contained.
- Updated all examples to use proper variable interpolation and file content syntax.
- Added troubleshooting entries for SharkTank route-related issues.