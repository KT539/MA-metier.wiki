<html>
<body>
<!--StartFragment--><h2 data-start="157" data-end="180">Routes de navigation</h2>
<p data-start="182" data-end="305">Ces routes servent à afficher les différentes pages du site.<br data-start="242" data-end="245">
Elles utilisent la méthode <strong data-start="272" data-end="279">GET</strong> et renvoient du <strong data-start="296" data-end="304">HTML</strong>.</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Route | Description
-- | --
/ | Page de connexion (Login)
/teacher-dashboard | Tableau de bord enseignant
/student-area | Espace élève
/exercises_creation | Menu de création d'exercices
/play/classification[1-4]/:id | Pages de jeu spécifiques pour chaque exercice

</div></div>
<hr data-start="2219" data-end="2222">
<h2 data-start="2224" data-end="2250">📈 Suivi et progression</h2>
<h3 data-start="2252" data-end="2276">GET <code data-start="2260" data-end="2276">/api/level/:id</code></h3>
<p data-start="2278" data-end="2369"><strong data-start="2278" data-end="2293">Description</strong><br data-start="2293" data-end="2296">
Récupère les détails d’un niveau spécifique pour l’affichage côté client.</p>
<hr data-start="2371" data-end="2374">
<h3 data-start="2376" data-end="2400">POST <code data-start="2385" data-end="2400">/api/progress</code></h3>
<p data-start="2402" data-end="2454"><strong data-start="2402" data-end="2417">Description</strong><br data-start="2417" data-end="2420">
Enregistre le résultat d’un élève.</p>
<p data-start="2456" data-end="2471"><strong data-start="2456" data-end="2471">Body (JSON)</strong></p>
<pre class="overflow-visible! px-0!" data-start="2472" data-end="2542"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"studentId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">1</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"levelId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">10</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"isSuccess"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">true</span></span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<!--EndFragment-->
</body>
</html>