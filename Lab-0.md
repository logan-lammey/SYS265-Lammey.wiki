Passwords 
BriskMint643
## Outside Research
* sconfig

**I did not know you could use sconfig for setup on systems with gui. this is a command that is used to launch server config tools which is a text based interface that can be used to manage core settings on a windows server.**
* Installing Via Service Core

**This is the first time we have had an AD without a GUI installed so this was interesting to do. From my research it also seemed that using service core is more optimized for usage with less clutter and less memory usage. The main problem with it is its hard to learn and is not built to be user friendly.**
* Using DNS through a separate computer with gui

**It was cool to use mgmt01 to connect to ad01 to add dns and while it was easy from my research with server core it seemed like if I knew the commands to do it there it would've been better for me to do it manually without the gui.**
<html>
<body>
<!--StartFragment--><h2 data-start="593" data-end="616">Network Architecture</h2>
<p data-start="618" data-end="639">The network includes:</p>
<ul data-start="641" data-end="828">
<li data-start="641" data-end="679">
<p data-start="643" data-end="679"><strong data-start="643" data-end="651">FW01</strong> – pfSense firewall/router</p>
</li>
<li data-start="680" data-end="713">
<p data-start="682" data-end="713"><strong data-start="682" data-end="691">WKS01</strong> – Windows 11 client</p>
</li>
<li data-start="714" data-end="774">
<p data-start="716" data-end="774"><strong data-start="716" data-end="724">AD01</strong> – Windows Server Core (Domain Controller + DNS)</p>
</li>
<li data-start="775" data-end="828">
<p data-start="777" data-end="828"><strong data-start="777" data-end="787">MGMT01</strong> – Windows Server GUI (Management Server)</p>
</li>
</ul>
<p data-start="830" data-end="903">The LAN network is <strong data-start="849" data-end="864">10.0.5.0/24</strong> and routes to the WAN through pfSense.</p>
<hr data-start="905" data-end="908">
<h2 data-start="910" data-end="937">Part 1 – Firewall (FW01)</h2>
<h3 data-start="939" data-end="958">Virtual Network</h3>
<ul data-start="960" data-end="1001">
<li data-start="960" data-end="983">
<p data-start="962" data-end="983">WAN: Public network</p>
</li>
<li data-start="984" data-end="1001">
<p data-start="986" data-end="1001">LAN: SYS265-LAN</p>
</li>
</ul>
<h3 data-start="1003" data-end="1028">pfSense Configuration</h3>
<ul data-start="1030" data-end="1189">
<li data-start="1030" data-end="1067">
<p data-start="1032" data-end="1067">WAN Interface: Assigned public IP</p>
</li>
<li data-start="1068" data-end="1098">
<p data-start="1070" data-end="1098">LAN Interface: <code data-start="1085" data-end="1098">10.0.5.2/24</code></p>
</li>
<li data-start="1099" data-end="1130">
<p data-start="1101" data-end="1130">Upstream Gateway: <code data-start="1119" data-end="1130">10.0.17.2</code></p>
</li>
<li data-start="1131" data-end="1147">
<p data-start="1133" data-end="1147">IPv6: Disabled</p>
</li>
<li data-start="1148" data-end="1171">
<p data-start="1150" data-end="1171">DHCP on LAN: Disabled</p>
</li>
<li data-start="1172" data-end="1189">
<p data-start="1174" data-end="1189">VLANs: Not used</p>
</li>
</ul>
<h3 data-start="1191" data-end="1214">Web Interface Setup</h3>
<p data-start="1216" data-end="1301">From WKS01, I logged into:<br data-start="1242" data-end="1245">
<code data-start="1245" data-end="1263">https://10.0.5.2</code><br data-start="1263" data-end="1266">
with credentials: <code data-start="1284" data-end="1301">admin / pfsense</code></p>
<p data-start="1303" data-end="1318">Wizard changes:</p>
<ul data-start="1319" data-end="1444">
<li data-start="1319" data-end="1347">
<p data-start="1321" data-end="1347">Hostname: <code data-start="1331" data-end="1347">fw01-firstname</code></p>
</li>
<li data-start="1348" data-end="1375">
<p data-start="1350" data-end="1375">Domain: <code data-start="1358" data-end="1375">firstname.local</code></p>
</li>
<li data-start="1376" data-end="1399">
<p data-start="1378" data-end="1399">DNS Server: <code data-start="1390" data-end="1399">8.8.8.8</code></p>
</li>
<li data-start="1400" data-end="1444">
<p data-start="1402" data-end="1444">Unchecked “Block RFC1918 Private Networks”</p>
</li>
</ul>
<h3 data-start="1446" data-end="1460">Validation</h3>
<p data-start="1462" data-end="1481">From pfSense shell:</p>
<ul data-start="1482" data-end="1516">
<li data-start="1482" data-end="1516">
<p data-start="1484" data-end="1516">Successfully pinged <code data-start="1504" data-end="1516">google.com</code></p>
</li>
</ul>
<hr data-start="1518" data-end="1521">
<h2 data-start="1523" data-end="1557">Part 2 – Windows Client (WKS01)</h2>
<h3 data-start="1559" data-end="1576">Configuration</h3>
<ul data-start="1578" data-end="1740">
<li data-start="1578" data-end="1617">
<p data-start="1580" data-end="1617">Username: Local admin account created</p>
</li>
<li data-start="1618" data-end="1647">
<p data-start="1620" data-end="1647">Hostname: <code data-start="1630" data-end="1647">wks01-firstname</code></p>
</li>
<li data-start="1648" data-end="1673">
<p data-start="1650" data-end="1673">Static IP: <code data-start="1661" data-end="1673">10.0.5.100</code></p>
</li>
<li data-start="1674" data-end="1700">
<p data-start="1676" data-end="1700">Netmask: <code data-start="1685" data-end="1700">255.255.255.0</code></p>
</li>
<li data-start="1701" data-end="1722">
<p data-start="1703" data-end="1722">Gateway: <code data-start="1712" data-end="1722">10.0.5.2</code></p>
</li>
<li data-start="1723" data-end="1740">
<p data-start="1725" data-end="1740">DNS: <code data-start="1730" data-end="1740">10.0.5.2</code></p>
</li>
</ul>
<h3 data-start="1742" data-end="1756">Validation</h3>
<ul data-start="1758" data-end="1825">
<li data-start="1758" data-end="1790">
<p data-start="1760" data-end="1790">Successfully pinged <code data-start="1780" data-end="1790">10.0.5.2</code></p>
</li>
<li data-start="1791" data-end="1825">
<p data-start="1793" data-end="1825">Resolved and pinged <code data-start="1813" data-end="1825">google.com</code></p>
</li>
</ul>
<hr data-start="1827" data-end="1830">
<h2 data-start="1832" data-end="1862">Part 3 – AD01 (Server Core)</h2>
<h3 data-start="1864" data-end="1897">Network Setup (via <code data-start="1887" data-end="1896">sconfig</code>)</h3>
<ul data-start="1899" data-end="2036">
<li data-start="1899" data-end="1915">
<p data-start="1901" data-end="1915">IP: <code data-start="1905" data-end="1915">10.0.5.5</code></p>
</li>
<li data-start="1916" data-end="1942">
<p data-start="1918" data-end="1942">Netmask: <code data-start="1927" data-end="1942">255.255.255.0</code></p>
</li>
<li data-start="1943" data-end="1964">
<p data-start="1945" data-end="1964">Gateway: <code data-start="1954" data-end="1964">10.0.5.2</code></p>
</li>
<li data-start="1965" data-end="1982">
<p data-start="1967" data-end="1982">DNS: <code data-start="1972" data-end="1982">10.0.5.2</code></p>
</li>
<li data-start="1983" data-end="2011">
<p data-start="1985" data-end="2011">Hostname: <code data-start="1995" data-end="2011">ad01-firstname</code></p>
</li>
<li data-start="2012" data-end="2036">
<p data-start="2014" data-end="2036">Windows Update: Manual</p>
</li>
</ul>
<h3 data-start="2038" data-end="2066">Install Active Directory</h3>
<p data-start="2068" data-end="2085">Using PowerShell:</p>
<pre class="overflow-visible! px-0!" data-start="2087" data-end="2217"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-powershell"><span><span><span class="hljs-built_in">Install-WindowsFeature</span></span><span> AD</span><span><span class="hljs-literal">-Domain-Services</span></span><span> </span><span><span class="hljs-literal">-IncludeManagementTools</span></span><span>
</span><span><span class="hljs-built_in">Install-ADDSForest</span></span><span> </span><span><span class="hljs-literal">-DomainName</span></span><span> firstname.local
</span></span></code></div></div></pre>
<p data-start="2219" data-end="2232">After reboot:</p>
<ul data-start="2233" data-end="2314">
<li data-start="2233" data-end="2266">
<p data-start="2235" data-end="2266">Confirmed login as Domain Admin</p>
</li>
<li data-start="2267" data-end="2314">
<p data-start="2269" data-end="2314">Local admin is no longer available (expected)</p>
</li>
</ul>
<hr data-start="2316" data-end="2319">
<h2 data-start="2321" data-end="2359">Part 4 – MGMT01 (Management Server)</h2>
<h3 data-start="2361" data-end="2378">Network Setup</h3>
<ul data-start="2380" data-end="2506">
<li data-start="2380" data-end="2397">
<p data-start="2382" data-end="2397">IP: <code data-start="2386" data-end="2397">10.0.5.10</code></p>
</li>
<li data-start="2398" data-end="2419">
<p data-start="2400" data-end="2419">Gateway: <code data-start="2409" data-end="2419">10.0.5.2</code></p>
</li>
<li data-start="2420" data-end="2437">
<p data-start="2422" data-end="2437">DNS: <code data-start="2427" data-end="2437">10.0.5.5</code></p>
</li>
<li data-start="2438" data-end="2468">
<p data-start="2440" data-end="2468">Hostname: <code data-start="2450" data-end="2468">mgmt01-firstname</code></p>
</li>
<li data-start="2469" data-end="2506">
<p data-start="2471" data-end="2506">Joined to domain: <code data-start="2489" data-end="2506">firstname.local</code></p>
</li>
</ul>
<h3 data-start="2508" data-end="2530">Features Installed</h3>
<p data-start="2532" data-end="2553">Using Server Manager:</p>
<ul data-start="2554" data-end="2587">
<li data-start="2554" data-end="2566">
<p data-start="2556" data-end="2566">RSAT tools</p>
</li>
<li data-start="2567" data-end="2573">
<p data-start="2569" data-end="2573">ADUC</p>
</li>
<li data-start="2574" data-end="2587">
<p data-start="2576" data-end="2587">DNS Manager</p>
</li>
</ul>
<p data-start="2589" data-end="2624">Added AD01 to managed servers list.</p>
<hr data-start="2626" data-end="2629">
<h2 data-start="2631" data-end="2655">Part 5 – Domain Users</h2>
<p data-start="2657" data-end="2673">Created in ADUC:</p>
<ul data-start="2675" data-end="2716">
<li data-start="2675" data-end="2693">
<p data-start="2677" data-end="2693"><code data-start="2677" data-end="2693">first.lastname</code></p>
</li>
<li data-start="2694" data-end="2716">
<p data-start="2696" data-end="2716"><code data-start="2696" data-end="2716">first.lastname-adm</code></p>
</li>
</ul>
<p data-start="2718" data-end="2748">Added <code data-start="2724" data-end="2744">first.lastname-adm</code> to:</p>
<ul data-start="2749" data-end="2768">
<li data-start="2749" data-end="2768">
<p data-start="2751" data-end="2768"><strong data-start="2751" data-end="2768">Domain Admins</strong></p>
</li>
</ul>
<hr data-start="2770" data-end="2773">
<h2 data-start="2775" data-end="2804">Part 6 – DNS Configuration</h2>
<h3 data-start="2806" data-end="2829">Reverse Lookup Zone</h3>
<p data-start="2831" data-end="2856">Created reverse zone for:</p>
<pre class="overflow-visible! px-0!" data-start="2857" data-end="2876"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>10.0.5.0/24
</span></span></code></div></div></pre>
<h3 data-start="2878" data-end="2899">A and PTR Records</h3>
<p data-start="2901" data-end="2909">Created:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Hostname | IP
-- | --
fw01 | 10.0.5.2
ad01 | 10.0.5.5
mgmt01 | 10.0.5.10

</div></div>
<p data-start="3037" data-end="3080">Verified PTR records exist for all systems.</p><!--EndFragment-->
</body>
</html>
