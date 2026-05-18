<script>

const linkedin = 'www.linkedin.com/in/mateus-mesko';

const github = 'https://github.com/mateusmesko';

const website = 'https://www.mesko.com.br/';

</script>

<section class="min-h-screen bg-[#10141f] flex items-center justify-center p-8">

    <div
        class="bg-[#1a2233] border border-slate-700 rounded-3xl p-10 shadow-2xl max-w-[700px] w-full text-white"
    >

        <h1 class="text-4xl font-bold mb-6">

            Sobre

        </h1>

        <p class="text-slate-300 text-lg leading-relaxed mb-10">

            Projeto desenvolvido utilizando
            <span class="text-cyan-400 font-semibold">
                SvelteKit
            </span>
            +
            <span class="text-cyan-400 font-semibold">
                TailwindCSS
            </span>.

        </p>

        <div class="space-y-6">

            <!-- LINKEDIN -->

            <div
                class="bg-[#222c40] rounded-2xl p-5 hover:border-cyan-400 border border-transparent transition"
            >

                <h2 class="text-xl font-bold text-cyan-300 mb-2">
                    LinkedIn
                </h2>

                <a
                    href={linkedin}
                    target="_blank"
                    class="text-slate-200 hover:text-cyan-400 break-all"
                >
                    {linkedin}
                </a>

            </div>

            <!-- GITHUB -->

            <div
                class="bg-[#222c40] rounded-2xl p-5 hover:border-purple-400 border border-transparent transition"
            >

                <h2 class="text-xl font-bold text-purple-300 mb-2">
                    GitHub
                </h2>

                <a
                    href={github}
                    target="_blank"
                    class="text-slate-200 hover:text-purple-400 break-all"
                >
                    {github}
                </a>

            </div>

            <!-- WEBSITE -->

            <div
                class="bg-[#222c40] rounded-2xl p-5 hover:border-green-400 border border-transparent transition"
            >

                <h2 class="text-xl font-bold text-green-300 mb-2">
                    Website
                </h2>

                <a
                    href={website}
                    target="_blank"
                    class="text-slate-200 hover:text-green-400 break-all"
                >
                    {website}
                </a>

            </div>

        </div>

    </div>

</section>