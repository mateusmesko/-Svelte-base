<script>

import produtos from '$lib/data/produtos.json';

let modalAberto = $state(false);
let produtoSelecionado = $state(null);

function abrirModal(produto) {

    produtoSelecionado = produto;
    modalAberto = true;

}

function fecharModal() {

    modalAberto = false;

}

function confirmarCompra() {

    alert(`Compra confirmada: ${produtoSelecionado.nome}`);

    fecharModal();

}

</script>

<section class="min-h-screen bg-[#10141f] text-white">

    <!-- HERO -->

    <div class="px-10 py-16">

        <h1 class="text-5xl font-bold mb-3">
            Featured Games
        </h1>

        <p class="text-slate-400 text-lg">
            Discover incredible offers.
        </p>

    </div>

    <!-- GRID -->

    <div class="px-10 pb-16 grid grid-cols-1 md:grid-cols-2 gap-8">

        {#each produtos as produto}

        <div
            class="bg-[#1a2233] rounded-2xl overflow-hidden shadow-2xl hover:scale-[1.02] transition duration-300"
        >

            <!-- IMAGE -->

            <img
                src={produto.imagem}
                alt={produto.nome}
                class="h-[250px] w-full object-cover"
            />

            <!-- BODY -->

            <div class="p-6">

                <div class="flex justify-between items-start mb-4">

                    <div>

                        <h2 class="text-2xl font-bold">
                            {produto.nome}
                        </h2>

                        <p class="text-sm text-cyan-400">
                            {produto.categoria}
                        </p>

                    </div>

                    <span
                        class="bg-green-500 text-black font-bold px-3 py-1 rounded-lg"
                    >
                        -{produto.desconto}%
                    </span>

                </div>

                <p class="text-slate-400 mb-6">
                    {produto.descricao}
                </p>

                <div class="flex justify-between items-center">

                    <span class="text-3xl text-cyan-400 font-bold">

                        R$ {produto.preco.toFixed(2)}

                    </span>

                    <button
                        onclick={() => abrirModal(produto)}
                        class="bg-cyan-500 hover:bg-cyan-400 text-black px-6 py-3 rounded-lg font-bold transition"
                    >
                        Comprar
                    </button>

                </div>

            </div>

        </div>

        {/each}

    </div>

</section>

<!-- MODAL -->

{#if modalAberto}

<div
    class="fixed inset-0 z-[9999] bg-black/85 backdrop-blur-sm flex items-center justify-center p-4"
>

    <!-- RAINBOW BORDER -->

    <div
        class="p-[2px] rounded-3xl bg-gradient-to-r from-cyan-400 via-purple-500 via-pink-500 to-green-400"
    >

        <div
            class="bg-[#171d2b] border border-slate-700/50 rounded-3xl p-8 w-full max-w-[520px] shadow-[0_0_45px_rgba(59,130,246,0.25)]"
        >

            <h2 class="text-4xl font-bold text-white mb-6">

                Confirm Purchase

            </h2>

            <img
                src={produtoSelecionado.imagem}
                alt={produtoSelecionado.nome}
                class="rounded-2xl mb-6 w-full h-[240px] object-cover"
            />

            <h3 class="text-3xl font-bold text-slate-100 mb-3">

                {produtoSelecionado.nome}

            </h3>

            <p class="text-slate-300 text-lg leading-relaxed mb-8">

                {produtoSelecionado.descricao}

            </p>

            <div class="flex justify-between items-center mb-10">

                <span class="text-4xl text-cyan-300 font-extrabold">

                    R$ {produtoSelecionado.preco.toFixed(2)}

                </span>

                <span
                    class="bg-gradient-to-r from-green-400 to-cyan-400 text-black px-4 py-2 rounded-xl font-extrabold shadow-lg"
                >

                    -{produtoSelecionado.desconto}%

                </span>

            </div>

            <div class="flex justify-end gap-4">

                <button
                    onclick={fecharModal}
                    class="bg-slate-700 hover:bg-slate-600 text-slate-100 px-6 py-3 rounded-xl transition duration-300"
                >
                    Cancelar
                </button>

                <button
                    onclick={confirmarCompra}
                    class="bg-gradient-to-r from-cyan-400 via-blue-500 to-purple-500 hover:scale-105 text-white px-6 py-3 rounded-xl font-bold transition duration-300 shadow-lg"
                >
                    Confirmar Compra
                </button>

            </div>

        </div>

    </div>

</div>

{/if}