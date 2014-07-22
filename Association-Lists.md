An association list (`dl`) contains at least 0 term-description groups. A single **term-description group** consists of at least 1 term (`dt`) followed by at least 1 description (`dd`).

The order of the term-description groups is *irrelevant* by default.


		<p class="P">If there are multiple <code>dt</code> Elements in a particular term-description
			group, the order of terms must be <a class="Link" href="#d-order-irrelevant">irrelevant</a>,
			and these terms must be <em>alternative</em> such that either term or multiple terms,
			<em>but possibly not all</em> terms, are related to the description(s) in the same group.
			If authors want <em>all</em> terms to apply to a value in one term-description group,
			they must use a single <code>dt</code> Element containing only and exactly 1
			<a class="Link" href="#sem-list"><code>ul</code> Element or <code>ol</code> Element</a>,
			whose <code>li</code> children correspond to the terms. A <code>dt &gt; ul:only-child</code>
			indicates that the terms in the term-description group are <a class="Link"
			href="#d-order-irrelevant">unordered</a> (the default behavior, except that <em>all</em>
			terms are applicable). A <code>dt &gt; ol:only-child</code> indicates that the terms are
			<a class="Link" href="#d-order-relevant">ordered</a>.</p>
		<p class="P">If there are multiple <code>dd</code> Elements in a particular group, the
			order of descriptions must also be <a class="Link" href="#d-order-irrelevant">irrelevant</a>,
			and the descriptions must be <em>alternative</em> such that either or multiple, but
			<em>possibly not all</em>, descriptions are related to the terms(s) in the same group.
			If authors want <em>all</em> values to apply to a name in one term-description group,
			they must use a single <code>dd</code> Element containing only and exactly 1
			<a class="Link" href="#sem-list"><code>ul</code> Element or <code>ol</code> Element</a>,
			whose <code>li</code> children correspond to the descriptions. A <code>dd &gt; ul:only-child</code>
			indicates that the descriptions in the group are <a class="Link"
			href="#d-order-irrelevant">unordered</a>, while a <code>dd &gt; ol:only-child</code>
			indicates that the descriptions are <a href="#d-order-relevant">ordered</a>.</p>



The <code>dl[data-*=&quot;&quot;]</code> attribute may be specified to indicate that <strong>the order of <em>term-description groups</em> is <a class="Link" href="#d-order-relevant">relevant</a>.</strong> This does not, however, indicate anything about the order of terms or descriptions within a term-description group. Those, by defualt, are order-irrelevant.