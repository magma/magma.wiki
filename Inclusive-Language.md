Non-inclusive language violates [the code of conduct](https://github.com/magma/magma/blob/master/CODE_OF_CONDUCT.md) and repels contributors. Do not introduce new usage of the non-inclusive terms listed below. This rule applies but is not limited to source code, comments, documentation, and branch names. Replacement terms may vary by area or subsystem but should aim to follow updated industry standards when possible.

Legacy usage should be updated as soon as possible. 

Exceptions are allowed for maintaining existing implementations or adding new implementations of industry standard specifications governed externally to the Magma open source community, but should be updated as soon as updated industry standard specifications become available or new terms are publicly announced by the governing body.

This coding rule was inspired by similar rules [in Linux](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=49decddd39e5f6132ccd7d9fdc3d7c470b0061bb) and [in Zephyr](https://docs.zephyrproject.org/3.1.0/contribute/coding_guidelines/index.html#coding-guideline-inclusive-language).

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr><th><p>Offensive Terms</p></th>
<th><p>Recommended Replacements</p></th>
</tr>
</thead>
<tbody>
<tr><td><p><code>{master,leader} / slave</code></p></td>
<td><ul>
<li><p><code>{primary,main} / {secondary,replica}</code></p></li>
<li><p><code>{initiator,requester} / {target,responder}</code></p></li>
<li><p><code>{controller,host} / {device,worker,proxy,target}</code></p></li>
<li><p><code>director / performer</code></p></li>
<li><p><code>central / peripheral</code></p></li>
</ul>
</td>
</tr>
<tr><td><p><code>blacklist / whitelist</code></p></td>
<td><ul>
<li><p><code>denylist / allowlist</code></p></li>
<li><p><code>blocklist / allowlist</code></p></li>
<li><p><code>rejectlist / acceptlist</code></p></li>
</ul>
</td>
</tr>
<tr><td><p><code>grandfather policy</code></p></td>
<td><ul>
<li><p><code>legacy</code></p></li>
</ul>
</td>
</tr>
<tr><td><p><code>sanity</code></p></td>
<td><ul>
<li><p><code>coherence</code></p></li>
<li><p><code>confidence</code></p></li>
</ul>
</td>
</tr>
</tbody>
</table>



