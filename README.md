# Comportamiento_Humano_Temas_1_al_6
Temas y subtemas de comportamiento humano
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Comportamiento Organizacional · Temas Interactivos</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Roboto, system-ui, sans-serif;
            background: #f4f7fc;
            color: #1e2a3a;
            padding: 2rem 1.5rem;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .container {
            max-width: 960px;
            width: 100%;
        }

        header {
            text-align: center;
            margin-bottom: 2.5rem;
        }

        header h1 {
            font-size: 2.6rem;
            font-weight: 700;
            color: #0b2a4a;
            letter-spacing: -0.5px;
            background: linear-gradient(145deg, #0b2a4a, #1f4b7a);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            display: inline-block;
        }

        header .sub {
            font-size: 1.1rem;
            color: #3e5f7a;
            margin-top: 0.3rem;
            border-top: 2px solid #cfddee;
            padding-top: 0.8rem;
            display: inline-block;
            font-weight: 400;
        }

        /* Tarjetas de temas */
        .tema-card {
            background: #ffffff;
            border-radius: 20px;
            box-shadow: 0 8px 24px rgba(0, 20, 40, 0.08);
            margin-bottom: 1.2rem;
            overflow: hidden;
            transition: box-shadow 0.2s ease;
            border: 1px solid #e9eef4;
        }

        .tema-card:hover {
            box-shadow: 0 12px 32px rgba(0, 30, 60, 0.12);
        }

        .tema-header {
            padding: 1.2rem 1.8rem;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: #ffffff;
            transition: background 0.2s;
            user-select: none;
        }

        .tema-header:hover {
            background: #f0f6fe;
        }

        .tema-header .titulo {
            display: flex;
            align-items: baseline;
            gap: 0.75rem;
            flex-wrap: wrap;
        }

        .tema-header .numero {
            font-weight: 700;
            font-size: 1.2rem;
            color: #1f6ea0;
            background: #e3edf9;
            padding: 0.2rem 0.9rem;
            border-radius: 40px;
            letter-spacing: 0.3px;
        }

        .tema-header .nombre {
            font-weight: 600;
            font-size: 1.25rem;
            color: #142b44;
        }

        .tema-header .icono {
            font-size: 1.8rem;
            color: #7a9bc0;
            transition: transform 0.3s ease;
            line-height: 1;
        }

        .tema-card.abierto .icono {
            transform: rotate(180deg);
        }

        /* Cuerpo del tema (subtemas) */
        .tema-body {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.45s cubic-bezier(0.33, 1, 0.68, 1), padding 0.3s ease;
            padding: 0 1.8rem;
            background: #fafcff;
            border-top: 1px solid transparent;
        }

        .tema-card.abierto .tema-body {
            max-height: 1800px; /* suficiente para todo el contenido */
            padding: 1.5rem 1.8rem 1.8rem;
            border-top-color: #dce6f0;
        }

        .subtema {
            margin-bottom: 1.1rem;
            padding-left: 0.2rem;
        }

        .subtema:last-child {
            margin-bottom: 0;
        }

        .subtema .sub-titulo {
            font-weight: 600;
            color: #1a3c5e;
            font-size: 1rem;
            display: flex;
            align-items: baseline;
            gap: 0.4rem;
            flex-wrap: wrap;
        }

        .subtema .sub-titulo .codigo {
            font-weight: 700;
            color: #2c6b9e;
            background: #e5eef9;
            padding: 0.1rem 0.6rem;
            border-radius: 30px;
            font-size: 0.8rem;
            letter-spacing: 0.2px;
        }

        .subtema .sub-desc {
            color: #2c405a;
            margin-top: 0.2rem;
            font-size: 0.95rem;
            line-height: 1.5;
            padding-left: 0.2rem;
            border-left: 3px solid #c7d9eb;
            padding-left: 0.8rem;
        }

        .subtema .sub-desc strong {
            color: #0f3b60;
        }

        /* Fuentes */
        .fuentes {
            margin-top: 1.5rem;
            padding-top: 1rem;
            border-top: 1px dashed #cbdae9;
            font-size: 0.9rem;
            color: #2e4a6a;
        }

        .fuentes .label {
            font-weight: 600;
            color: #1f4b7a;
            display: block;
            margin-bottom: 0.3rem;
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 0.3px;
        }

        .fuentes ul {
            list-style: none;
            padding: 0;
            margin: 0;
            display: flex;
            flex-wrap: wrap;
            gap: 0.3rem 1.5rem;
        }

        .fuentes li {
            position: relative;
            padding-left: 1.2rem;
            font-size: 0.9rem;
            line-height: 1.5;
        }

        .fuentes li::before {
            content: "•";
            position: absolute;
            left: 0;
            color: #3b7db0;
            font-weight: bold;
        }

        /* Responsive */
        @media (max-width: 640px) {
            body { padding: 1rem 0.8rem; }
            header h1 { font-size: 2rem; }
            .tema-header { padding: 1rem 1.2rem; flex-wrap: wrap; }
            .tema-header .nombre { font-size: 1.05rem; }
            .tema-body { padding: 0 1.2rem; }
            .tema-card.abierto .tema-body { padding: 1rem 1.2rem 1.4rem; }
            .subtema .sub-desc { font-size: 0.9rem; }
            .fuentes ul { flex-direction: column; gap: 0.2rem; }
        }

        /* small touch */
        .tema-header:active {
            background: #e3edf7;
        }

        /* scroll suave */
        html {
            scroll-behavior: smooth;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🧠 Comportamiento Organizacional</h1>
            <div class="sub">Toca o haz clic en cada tema para desplegar sus subtemas</div>
        </header>

        <main id="temas-container"></main>
    </div>

    <script>
        (function() {
            // --------------------------------------------------------------
            // DATOS: 6 temas con subtemas y fuentes (extraídos del PDF)
            // --------------------------------------------------------------
            const temasData = [{
                id: 1,
                titulo: "La organización",
                subtemas: [
                    { codigo: "1.1", desc: "Las organizaciones como sistemas expuestos a lo contingente: no existe una única forma óptima de organizarse; todo depende del entorno." },
                    { codigo: "1.1.2 / 1.1.3", desc: "Subsistemas y subsistema psicosocial: la organización se divide en partes interdependientes (técnico, estructural, administrativo). El psicosocial abarca comportamiento individual, motivación, dinámicas de grupo e influencia social." },
                    { codigo: "1.2", desc: "Cultura, clima y comportamiento: la cultura engloba valores y creencias compartidas; el clima es la percepción psicológica del ambiente. Ambos dictan cómo interactúan individuos y grupos." },
                    { codigo: "1.3.1", desc: "Diversidad cultural e inestabilidad: adaptación a equipos globales y mercados laborales fluctuantes." },
                    { codigo: "1.3.2", desc: "Complejidad, innovación y cambio: necesidad de estructuras orgánicas para fomentar la creatividad ante problemas técnicos y sociales complejos." }
                ],
                fuentes: [
                    "Kast, F. y Rosenzweig, J. (1998). Administración en las organizaciones. Enfoque de sistemas y de contingencias.",
                    "Katz, D. y Kahn, R. (1997). Psicología social de las organizaciones."
                ]
            }, {
                id: 2,
                titulo: "El individuo en la organización",
                subtemas: [
                    { codigo: "2.1", desc: "La persona (Unidad biopsicosocial): se analiza desde lo biológico (física), psicológico (mente) y social (interacción)." },
                    { codigo: "2.1.2 / 2.1.3", desc: "Percepción y actividad intelectual: cómo el individuo interpreta el entorno, procesa información técnica y toma decisiones." },
                    { codigo: "2.1.4 / 2.1.5", desc: "Emociones, actitudes, valores y motivación: impulsos internos que dirigen el comportamiento hacia una meta y la frustración ante obstáculos." },
                    { codigo: "2.2.1", desc: "Aprendizaje en las organizaciones: importancia y modelos. Las organizaciones que aprenden se adaptan más rápido. Se aplican condicionamiento operante y aprendizaje social cognitivo para retener talento y optimizar procesos." }
                ],
                fuentes: [
                    "Newstrom, J. W. (2007). Comportamiento humano en el trabajo.",
                    "Zepeda, F. (1999). Psicología organizacional."
                ]
            }, {
                id: 3,
                titulo: "Grupos y conflictos en la organización",
                subtemas: [
                    { codigo: "3.1 / 3.2", desc: "Grupos y Equipos de trabajo: un grupo comparte información, pero un equipo genera sinergia positiva mediante esfuerzo coordinado, crucial para proyectos de diseño o investigación." },
                    { codigo: "3.3", desc: "Toma de decisiones: elegir entre alternativas. La toma grupal aporta más perspectivas y aceptación técnica, aunque consume más tiempo que la individual." },
                    { codigo: "3.4.1 / 3.4.2", desc: "Proceso y ámbitos del conflicto: el conflicto no siempre es negativo; puede estimular la innovación. Puede darse a nivel interpersonal, intergrupal u organizacional." },
                    { codigo: "3.4.3", desc: "Estrategias de manejo: evasión, acomodación, competencia, compromiso y colaboración." }
                ],
                fuentes: [
                    "Jennings, D. y Watman, S. (1996). Toma de decisiones. Un enfoque integrado.",
                    "Newstrom, J. W. (2007). Comportamiento humano en el trabajo."
                ]
            }, {
                id: 4,
                titulo: "Comunicación en la organización",
                subtemas: [
                    { codigo: "4.1.1", desc: "Proceso y barreras de la comunicación interpersonal: incluye emisor, mensaje, canal y receptor. Barreras físicas (ruido), semánticas (jergas) o psicológicas (prejuicios)." },
                    { codigo: "4.2.1 / 4.2.2", desc: "Proceso, importancia y problemas de la comunicación organizacional: flujos formales (descendente, ascendente, lateral) e informales. Problemas comunes: filtrado de información y sobrecarga." }
                ],
                fuentes: [
                    "Newstrom, J. W. (2007). Comportamiento humano en el trabajo.",
                    "Zepeda, F. (1999). Psicología organizacional."
                ]
            }, {
                id: 5,
                titulo: "Liderazgo en las organizaciones",
                subtemas: [
                    { codigo: "5.1.1 / 5.1.2", desc: "Elementos y desarrollo del liderazgo: interacción dinámica entre líder, seguidores y situación (contexto técnico o social). Requiere autoconocimiento y madurez." },
                    { codigo: "5.1.3", desc: "Perspectivas y modelos: desde la teoría de los rasgos hasta modelos contemporáneos como el liderazgo transformacional y transaccional." },
                    { codigo: "5.2.1 / 5.2.2", desc: "Gestión, cambio y decisiones: el líder actúa como agente de cambio y facilita la toma de decisiones, guiando a la organización a través de transiciones operativas o de mercado." }
                ],
                fuentes: [
                    "Hugues, R., Ginnett, R. y Curphy, G. (2007). Liderazgo. Cómo aprovechar las lecciones de la experiencia.",
                    "Rabouin, R. R. (2007). El sentido del Liderazgo."
                ]
            }, {
                id: 6,
                titulo: "Estrés laboral",
                subtemas: [
                    { codigo: "6.1 / 6.2", desc: "Desarrollo y consecuencias del estrés: surge cuando las demandas superan los recursos del individuo. Causa efectos fisiológicos (enfermedades), psicológicos (ansiedad) y organizacionales (ausentismo, baja productividad)." },
                    { codigo: "6.3", desc: "Síndrome de 'quemarse en el trabajo' (burnout): agotamiento crónico caracterizado por despersonalización, fatiga emocional y baja realización personal." },
                    { codigo: "6.4", desc: "Estrategias de prevención: rediseño del puesto, programas de bienestar, técnicas de relajación y gestión del tiempo." }
                ],
                fuentes: [
                    "Newstrom, J. W. (2007). Comportamiento humano en el trabajo.",
                    "Zepeda, F. (1999). Psicología organizacional."
                ]
            }];

            // --------------------------------------------------------------
            // Renderizado dinámico
            // --------------------------------------------------------------
            const container = document.getElementById('temas-container');

            function renderTemas() {
                let html = '';
                temasData.forEach((tema, index) => {
                    const temaId = `tema-${tema.id}`;
                    // Construir subtemas
                    let subtemasHtml = '';
                    tema.subtemas.forEach(st => {
                        subtemasHtml += `
                            <div class="subtema">
                                <div class="sub-titulo">
                                    <span class="codigo">${st.codigo}</span>
                                    <span>${st.desc.split(':')[0]}</span>
                                </div>
                                <div class="sub-desc">${st.desc}</div>
                            </div>
                        `;
                    });

                    // Fuentes
                    let fuentesHtml = '';
                    if (tema.fuentes && tema.fuentes.length) {
                        const items = tema.fuentes.map(f => `<li>${f}</li>`).join('');
                        fuentesHtml = `
                            <div class="fuentes">
                                <span class="label">📚 Fuentes base</span>
                                <ul>${items}</ul>
                            </div>
                        `;
                    }

                    html += `
                        <div class="tema-card" id="${temaId}">
                            <div class="tema-header" data-target="${temaId}">
                                <div class="titulo">
                                    <span class="numero">Tema ${tema.id}</span>
                                    <span class="nombre">${tema.titulo}</span>
                                </div>
                                <span class="icono">▾</span>
                            </div>
                            <div class="tema-body">
                                ${subtemasHtml}
                                ${fuentesHtml}
                            </div>
                        </div>
                    `;
                });

                container.innerHTML = html;

                // --------------------------------------------------------------
                // Eventos: toggle de acordeón
                // --------------------------------------------------------------
                const headers = container.querySelectorAll('.tema-header');
                headers.forEach(header => {
                    header.addEventListener('click', function(e) {
                        const targetId = this.getAttribute('data-target');
                        const card = document.getElementById(targetId);
                        if (!card) return;

                        // Cerrar otros temas (opcional: acordeón puro)
                        // Si quieres que se cierren los demás, descomenta:
                        // container.querySelectorAll('.tema-card').forEach(c => {
                        //     if (c.id !== targetId) c.classList.remove('abierto');
                        // });

                        // Alternar el estado del clickeado
                        card.classList.toggle('abierto');
                    });
                });

                // Por defecto, abrir el primer tema (opcional)
                // container.querySelector('.tema-card')?.classList.add('abierto');
            }

            renderTemas();
        })();
    </script>
</body>
</html>
