Example integration with Knockout.js

Mailing list thread: https://groups.google.com/forum/?fromgroups#!topic/select2/L4Alk72y3KQ

JSBin: http://f1v.co/r/e24d52e4

Pasted code for posterity:

# **Markup**
<div class="highlight highlight-text-html-basic"><pre>&lt;<span class="pl-ent">select</span> <span class="pl-e">data-bind</span>=<span class="pl-s"><span class="pl-pds">"</span>value: selectedState, select2: { data: states, placeholder: 'Select a State', allowClear: true, formatResult: format }<span class="pl-pds">"</span></span> <span class="pl-e">class</span>=<span class="pl-s"><span class="pl-pds">"</span>select2<span class="pl-pds">"</span></span> <span class="pl-e">style</span>=<span class="pl-s"><span class="pl-pds">"</span>width: 200px<span class="pl-pds">"</span></span>&gt;&lt;/<span class="pl-ent">select</span>&gt;
Selected: &lt;<span class="pl-ent">span</span> <span class="pl-e">data-bind</span>=<span class="pl-s"><span class="pl-pds">"</span>text: selectedState<span class="pl-pds">"</span></span>&gt;&lt;/<span class="pl-ent">span</span>&gt;</pre></div>

**# JavaScript**

<div class="highlight highlight-source-js"><pre><span class="pl-smi">ko</span>.<span class="pl-smi">bindingHandlers</span>.<span class="pl-smi">select2</span> <span class="pl-k">=</span> {
    <span class="pl-en">init</span><span class="pl-k">:</span> <span class="pl-k">function</span>(<span class="pl-smi">el</span>, <span class="pl-smi">valueAccessor</span>, <span class="pl-smi">allBindingsAccessor</span>, <span class="pl-smi">viewModel</span>) {
      <span class="pl-smi">ko</span>.<span class="pl-smi">utils</span>.<span class="pl-smi">domNodeDisposal</span>.<span class="pl-en">addDisposeCallback</span>(el, <span class="pl-k">function</span>() {
        <span class="pl-en">$</span>(el).<span class="pl-en">select2</span>(<span class="pl-s"><span class="pl-pds">'</span>destroy<span class="pl-pds">'</span></span>);
      });

      <span class="pl-k">var</span> allBindings <span class="pl-k">=</span> <span class="pl-en">allBindingsAccessor</span>(),
          select2 <span class="pl-k">=</span> <span class="pl-smi">ko</span>.<span class="pl-smi">utils</span>.<span class="pl-en">unwrapObservable</span>(<span class="pl-smi">allBindings</span>.<span class="pl-smi">select2</span>);

      <span class="pl-en">$</span>(el).<span class="pl-en">select2</span>(select2);
    },
    <span class="pl-en">update</span><span class="pl-k">:</span> <span class="pl-k">function</span> (<span class="pl-smi">el</span>, <span class="pl-smi">valueAccessor</span>, <span class="pl-smi">allBindingsAccessor</span>, <span class="pl-smi">viewModel</span>) {
        <span class="pl-k">var</span> allBindings <span class="pl-k">=</span> <span class="pl-en">allBindingsAccessor</span>();

        <span class="pl-k">if</span> (<span class="pl-s"><span class="pl-pds">"</span>value<span class="pl-pds">"</span></span> <span class="pl-k">in</span> allBindings) {
            <span class="pl-k">if</span> ((<span class="pl-smi">allBindings</span>.<span class="pl-smi">select2</span>.<span class="pl-c1">multiple</span> <span class="pl-k">||</span> <span class="pl-smi">el</span>.<span class="pl-c1">multiple</span>) <span class="pl-k">&amp;&amp;</span> <span class="pl-smi">allBindings</span>.<span class="pl-c1">value</span>().<span class="pl-c1">constructor</span> <span class="pl-k">!=</span> <span class="pl-c1">Array</span>) {                
                <span class="pl-en">$</span>(el).<span class="pl-en">val</span>(<span class="pl-smi">allBindings</span>.<span class="pl-c1">value</span>().<span class="pl-c1">split</span>(<span class="pl-s"><span class="pl-pds">'</span>,<span class="pl-pds">'</span></span>)).<span class="pl-en">trigger</span>(<span class="pl-s"><span class="pl-pds">'</span>change<span class="pl-pds">'</span></span>);
            }
            <span class="pl-k">else</span> {
                <span class="pl-en">$</span>(el).<span class="pl-en">val</span>(<span class="pl-smi">allBindings</span>.<span class="pl-c1">value</span>()).<span class="pl-en">trigger</span>(<span class="pl-s"><span class="pl-pds">'</span>change<span class="pl-pds">'</span></span>);
            }
        } <span class="pl-k">else</span> <span class="pl-k">if</span> (<span class="pl-s"><span class="pl-pds">"</span>selectedOptions<span class="pl-pds">"</span></span> <span class="pl-k">in</span> allBindings) {
            <span class="pl-k">var</span> converted <span class="pl-k">=</span> [];
            <span class="pl-k">var</span> <span class="pl-en">textAccessor</span> <span class="pl-k">=</span> <span class="pl-k">function</span>(<span class="pl-smi">value</span>) { <span class="pl-k">return</span> value; };
            <span class="pl-k">if</span> (<span class="pl-s"><span class="pl-pds">"</span>optionsText<span class="pl-pds">"</span></span> <span class="pl-k">in</span> allBindings) {
                <span class="pl-en">textAccessor</span> <span class="pl-k">=</span> <span class="pl-k">function</span>(<span class="pl-smi">value</span>) {
                    <span class="pl-k">var</span> <span class="pl-en">valueAccessor</span> <span class="pl-k">=</span> <span class="pl-k">function</span> (<span class="pl-smi">item</span>) { <span class="pl-k">return</span> item; }
                    <span class="pl-k">if</span> (<span class="pl-s"><span class="pl-pds">"</span>optionsValue<span class="pl-pds">"</span></span> <span class="pl-k">in</span> allBindings) {
                        <span class="pl-en">valueAccessor</span> <span class="pl-k">=</span> <span class="pl-k">function</span> (<span class="pl-smi">item</span>) { <span class="pl-k">return</span> item[<span class="pl-smi">allBindings</span>.<span class="pl-smi">optionsValue</span>]; }
                    }
                    <span class="pl-k">var</span> items <span class="pl-k">=</span> <span class="pl-smi">$</span>.<span class="pl-en">grep</span>(<span class="pl-smi">allBindings</span>.<span class="pl-c1">options</span>(), <span class="pl-k">function</span> (<span class="pl-smi">e</span>) { <span class="pl-k">return</span> <span class="pl-en">valueAccessor</span>(e) <span class="pl-k">==</span> value});
                    <span class="pl-k">if</span> (<span class="pl-smi">items</span>.<span class="pl-c1">length</span> <span class="pl-k">==</span> <span class="pl-c1">0</span> <span class="pl-k">||</span> <span class="pl-smi">items</span>.<span class="pl-c1">length</span> <span class="pl-k">&gt;</span> <span class="pl-c1">1</span>) {
                        <span class="pl-k">return</span> <span class="pl-s"><span class="pl-pds">"</span>UNKNOWN<span class="pl-pds">"</span></span>;
                    }
                    <span class="pl-k">return</span> items[<span class="pl-c1">0</span>][<span class="pl-smi">allBindings</span>.<span class="pl-smi">optionsText</span>];
                }
            }
            <span class="pl-smi">$</span>.<span class="pl-en">each</span>(<span class="pl-smi">allBindings</span>.<span class="pl-en">selectedOptions</span>(), <span class="pl-k">function</span> (<span class="pl-smi">key</span>, <span class="pl-smi">value</span>) {
                <span class="pl-smi">converted</span>.<span class="pl-c1">push</span>({id<span class="pl-k">:</span> value, text<span class="pl-k">:</span> <span class="pl-en">textAccessor</span>(value)});
            });
            <span class="pl-en">$</span>(el).<span class="pl-en">select2</span>(<span class="pl-s"><span class="pl-pds">"</span>data<span class="pl-pds">"</span></span>, converted);
        }
        <span class="pl-en">$</span>(el).<span class="pl-en">trigger</span>(<span class="pl-s"><span class="pl-pds">"</span>change<span class="pl-pds">"</span></span>);
    }
};

<span class="pl-k">function</span> <span class="pl-en">format</span>(<span class="pl-smi">state</span>) {
    <span class="pl-k">var</span> originalOption <span class="pl-k">=</span> <span class="pl-smi">state</span>.<span class="pl-smi">element</span>;
    <span class="pl-k">return</span> <span class="pl-smi">state</span>.<span class="pl-c1">text</span>.<span class="pl-c1">toUpperCase</span>();
}

<span class="pl-k">function</span> <span class="pl-en">State</span>(<span class="pl-smi">id</span>, <span class="pl-smi">text</span>, <span class="pl-smi">children</span>, <span class="pl-smi">disabled</span>) {
  <span class="pl-c1">this</span>.<span class="pl-c1">id</span> <span class="pl-k">=</span> id;
  <span class="pl-c1">this</span>.<span class="pl-c1">text</span> <span class="pl-k">=</span> text;
  <span class="pl-c1">this</span>.<span class="pl-c1">disabled</span> <span class="pl-k">=</span> disabled <span class="pl-k">||</span> <span class="pl-c1">false</span>;
  <span class="pl-c1">this</span>.<span class="pl-smi">children</span> <span class="pl-k">=</span> children;
}
<span class="pl-k">function</span> <span class="pl-en">City</span>(<span class="pl-smi">id</span>,<span class="pl-smi">text</span>,<span class="pl-smi">children</span>,<span class="pl-smi">disabled</span>) {
  <span class="pl-c1">this</span>.<span class="pl-c1">id</span> <span class="pl-k">=</span> id;
  <span class="pl-c1">this</span>.<span class="pl-c1">text</span> <span class="pl-k">=</span> text;
  <span class="pl-c1">this</span>.<span class="pl-c1">disabled</span> <span class="pl-k">=</span> disabled <span class="pl-k">||</span> <span class="pl-c1">false</span>;
  <span class="pl-c1">this</span>.<span class="pl-smi">children</span> <span class="pl-k">=</span> children;
}

<span class="pl-smi">State</span>.<span class="pl-c1">prototype</span>.<span class="pl-smi">toString</span> <span class="pl-k">=</span> <span class="pl-smi">City</span>.<span class="pl-c1">prototype</span>.<span class="pl-en">toString</span> <span class="pl-k">=</span><span class="pl-k">function</span>() {
  <span class="pl-k">return</span> <span class="pl-c1">this</span>.<span class="pl-c1">text</span> <span class="pl-k">+</span> <span class="pl-s"><span class="pl-pds">"</span>(<span class="pl-pds">"</span></span> <span class="pl-k">+</span> <span class="pl-c1">this</span>.<span class="pl-c1">id</span> <span class="pl-k">+</span> <span class="pl-s"><span class="pl-pds">"</span>)<span class="pl-pds">"</span></span>;
};

<span class="pl-k">var</span> <span class="pl-en">ViewModel</span> <span class="pl-k">=</span> <span class="pl-k">function</span> () {
  
    <span class="pl-c1">this</span>.<span class="pl-smi">states</span> <span class="pl-k">=</span> [
      <span class="pl-k">new</span> <span class="pl-en">State</span>(<span class="pl-s"><span class="pl-pds">"</span>AL<span class="pl-pds">"</span></span>, <span class="pl-s"><span class="pl-pds">"</span>Alabama<span class="pl-pds">"</span></span>,[],<span class="pl-c1">true</span>),
      <span class="pl-k">new</span> <span class="pl-en">State</span>(<span class="pl-s"><span class="pl-pds">"</span>AK<span class="pl-pds">"</span></span>, <span class="pl-s"><span class="pl-pds">"</span>Alaska<span class="pl-pds">"</span></span>, [ <span class="pl-k">new</span> <span class="pl-en">City</span>(<span class="pl-s"><span class="pl-pds">"</span>JU<span class="pl-pds">"</span></span>, <span class="pl-s"><span class="pl-pds">"</span>Juneau<span class="pl-pds">"</span></span>)]),
      <span class="pl-k">new</span> <span class="pl-en">State</span>(<span class="pl-s"><span class="pl-pds">"</span>AZ<span class="pl-pds">"</span></span>, <span class="pl-s"><span class="pl-pds">"</span>Arizona<span class="pl-pds">"</span></span>),
      <span class="pl-c">/* ... */</span>
      <span class="pl-k">new</span> <span class="pl-en">State</span>(<span class="pl-s"><span class="pl-pds">"</span>WV<span class="pl-pds">"</span></span>, <span class="pl-s"><span class="pl-pds">"</span>West Virginia<span class="pl-pds">"</span></span>),
      <span class="pl-k">new</span> <span class="pl-en">State</span>(<span class="pl-s"><span class="pl-pds">"</span>WI<span class="pl-pds">"</span></span>, <span class="pl-s"><span class="pl-pds">"</span>Wisconsin<span class="pl-pds">"</span></span>),
      <span class="pl-k">new</span> <span class="pl-en">State</span>(<span class="pl-s"><span class="pl-pds">"</span>WY<span class="pl-pds">"</span></span>, <span class="pl-s"><span class="pl-pds">"</span>Wyoming<span class="pl-pds">"</span></span>)
    ];
  
     <span class="pl-c1">this</span>.<span class="pl-smi">selectedState</span> <span class="pl-k">=</span> <span class="pl-smi">ko</span>.<span class="pl-en">observable</span>(<span class="pl-s"><span class="pl-pds">"</span>(none)<span class="pl-pds">"</span></span>);

};

<span class="pl-smi">ko</span>.<span class="pl-en">applyBindings</span>(<span class="pl-k">new</span> <span class="pl-en">ViewModel</span>());
</pre></div>