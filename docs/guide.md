# ARA 2693 · Seasons Chronicler · Horizons — Usage Guide

## English

### What this agent is
ARA 2693 is a local-first, trilingual (EN/PT/ES) earth & climate agent with a Seasons Chronicler role. It turns one fixed viewpoint into a year-long instrument: the same horizon, watched at solstices and equinoxes, reveals how Earth's tilted axis moves sunrise and sunset along the skyline, stretches and shortens the day, and changes the Sun's noon height and shadow lengths. Everything runs from a single `index.html`; favorites, notes, and quiz progress stay in your browser, and nothing is sent anywhere.

### Reading the seasonal horizon
- **Solstices** (around 21 June and 21 December) are the extremes: sunrise and sunset reach their farthest points along the horizon, day length peaks in one hemisphere while it bottoms out in the other, and the noon Sun is highest or lowest for the year.
- **Equinoxes** (around 20 March and 22 September) are the crossings: the Sun rises close to due east and sets close to due west almost everywhere, and day and night are nearly equal.
- Between these anchors the sunrise point migrates a little every day. Pick a landmark — a tower, a notch in a ridge, a tree — and log which landmark the Sun clears each week; in a few months you own a personal solar calendar drawn on your own skyline.
- **Hemispheres mirror each other.** When the northern horizon shows long June evenings, the southern horizon shows short ones. Always state your hemisphere and latitude before comparing seasonal notes with someone else.
- Near the equator the sunrise point swings modestly and day length barely changes; at high latitudes the swing is dramatic and twilight can last for hours. The tropics add a special case: the noon Sun can pass directly overhead twice a year.

### Using the page
1. Open `index.html` locally or on GitHub Pages and choose EN, PT, or ES.
2. Use the horizon calculator with your eye height to estimate how far the visible horizon lies and its dip angle; remember refraction typically extends the geometric distance by roughly 8%.
3. Search the facts for solstice, equinox, axial tilt, and twilight, star the ones you want to revisit, and keep a dated note for each observation: date, time, viewpoint, landmark, and weather.
4. Take the quiz after a field session, then try the interactive challenge to predict where the Sun will rise next month from the same spot.
5. Developers: run `node tests/run.mjs` before committing; CI runs the same suite on every push.

### Keeping a seasonal chronicle
- Photograph or sketch the same frame at the same clock time on the 21st of each month; the migrating sunrise and changing shadows become obvious in a contact sheet.
- Record first and last light, not only sunrise and sunset: twilight length is itself seasonal, longest near the summer solstice at high latitudes.
- Note phenology alongside astronomy — first blossom, first frost, migrating birds — but keep the two records separate: the sky follows the tilt, living things also follow weather.
- Never stare at the Sun, even at the horizon; use landmarks, shadows, and a pinhole projection instead. Dress for the season you are documenting, not the one you wish for.

### Limits
The agent teaches geometry and observation, not forecasting. Exact sunrise times depend on latitude, longitude, elevation, horizon obstructions, and refraction, so treat any single number as an estimate to verify against your own chronicle.

## Português (pt-BR)

### O que é este agente
O ARA 2693 é um agente de Terra e clima local-first e trilíngue (EN/PT/ES) com o papel de Cronista das Estações. Ele transforma um ponto de observação fixo em um instrumento de um ano inteiro: o mesmo horizonte, observado nos solstícios e equinócios, mostra como o eixo inclinado da Terra desloca o nascer e o pôr do sol ao longo da linha do horizonte, alonga e encurta o dia e muda a altura do Sol ao meio-dia e o comprimento das sombras. Tudo roda em um único `index.html`; favoritos, notas e progresso do quiz ficam no seu navegador, sem envio de dados.

### Lendo o horizonte sazonal
- **Solstícios** (por volta de 21 de junho e 21 de dezembro) são os extremos: o nascer e o pôr do sol atingem os pontos mais afastados no horizonte, a duração do dia é máxima em um hemisfério e mínima no outro, e o Sol do meio-dia está mais alto ou mais baixo no ano.
- **Equinócios** (por volta de 20 de março e 22 de setembro) são as travessias: o Sol nasce perto do leste e se põe perto do oeste em quase todo lugar, e dia e noite têm duração quase igual.
- Entre esses marcos, o ponto do nascer do sol migra um pouco a cada dia. Escolha uma referência — uma torre, uma brecha na serra, uma árvore — e registre semanalmente qual referência o Sol ultrapassa; em poucos meses você terá um calendário solar pessoal desenhado no seu próprio horizonte.
- **Os hemisférios se espelham.** Quando o horizonte norte mostra tardes longas em junho, o horizonte sul mostra tardes curtas. Informe sempre hemisfério e latitude antes de comparar registros sazonais.
- Perto do equador, o ponto do nascer do sol oscila pouco e a duração do dia quase não muda; em latitudes altas, a oscilação é dramática e o crepúsculo pode durar horas. Nos trópicos, o Sol do meio-dia pode passar a pino duas vezes por ano.

### Usando a página
1. Abra `index.html` localmente ou no GitHub Pages e escolha EN, PT ou ES.
2. Use a calculadora do horizonte com a altura dos olhos para estimar a distância do horizonte visível e seu ângulo de depressão; lembre que a refração costuma estender a distância geométrica em cerca de 8%.
3. Pesquise os fatos sobre solstício, equinócio, inclinação axial e crepúsculo, favorite os que quiser rever e mantenha uma nota datada de cada observação: data, hora, ponto de vista, referência e tempo.
4. Faça o quiz depois de uma sessão de campo e tente o desafio interativo de prever onde o Sol nascerá no mês seguinte do mesmo lugar.
5. Para desenvolver: rode `node tests/run.mjs` antes de commitar; o CI executa a mesma suíte a cada push.

### Mantendo uma crônica sazonal
- Fotografe ou desenhe o mesmo enquadramento, no mesmo horário, no dia 21 de cada mês; a migração do nascer do sol e as sombras ficam evidentes em uma folha de contato.
- Registre a primeira e a última luz, não só o nascer e o pôr do sol: a duração do crepúsculo também é sazonal, maior perto do solstício de verão em latitudes altas.
- Anote a fenologia junto com a astronomia — primeira floração, primeira geada, aves migratórias — mas mantenha os registros separados: o céu segue a inclinação, os seres vivos também seguem o tempo.
- Nunca olhe diretamente para o Sol, nem no horizonte; use referências, sombras e projeção por orifício. Vista-se para a estação que você está documentando.

### Limites
O agente ensina geometria e observação, não previsão. Horários exatos do nascer do sol dependem de latitude, longitude, altitude, obstáculos no horizonte e refração; trate qualquer número isolado como estimativa a conferir com a sua própria crônica.

## Español

### Qué es este agente
ARA 2693 es un agente de Tierra y clima local-first y trilingüe (EN/PT/ES) con el rol de Cronista de las Estaciones. Convierte un punto de observación fijo en un instrumento de un año entero: el mismo horizonte, observado en solsticios y equinoccios, muestra cómo el eje inclinado de la Tierra desplaza la salida y la puesta del Sol a lo largo del horizonte, alarga y acorta el día y cambia la altura del Sol al mediodía y la longitud de las sombras. Todo funciona desde un único `index.html`; favoritos, notas y progreso del cuestionario quedan en tu navegador, sin enviar datos.

### Leer el horizonte estacional
- **Solsticios** (hacia el 21 de junio y el 21 de diciembre) son los extremos: la salida y la puesta del Sol alcanzan sus puntos más alejados en el horizonte, la duración del día es máxima en un hemisferio y mínima en el otro, y el Sol del mediodía está más alto o más bajo del año.
- **Equinoccios** (hacia el 20 de marzo y el 22 de septiembre) son los cruces: el Sol sale cerca del este y se pone cerca del oeste en casi todas partes, y el día y la noche duran casi lo mismo.
- Entre esos hitos, el punto de salida del Sol migra un poco cada día. Elige una referencia —una torre, una brecha en la sierra, un árbol— y registra cada semana qué referencia supera el Sol; en pocos meses tendrás un calendario solar personal dibujado en tu propio horizonte.
- **Los hemisferios se espejan.** Cuando el horizonte norte muestra tardes largas en junio, el horizonte sur muestra tardes cortas. Indica siempre hemisferio y latitud antes de comparar registros estacionales.
- Cerca del ecuador, el punto de salida del Sol oscila poco y la duración del día apenas cambia; en latitudes altas, la oscilación es dramática y el crepúsculo puede durar horas. En los trópicos, el Sol del mediodía puede pasar por el cenit dos veces al año.

### Usar la página
1. Abre `index.html` localmente o en GitHub Pages y elige EN, PT o ES.
2. Usa la calculadora del horizonte con tu altura de ojos para estimar la distancia del horizonte visible y su ángulo de depresión; recuerda que la refracción suele extender la distancia geométrica alrededor de un 8%.
3. Busca los datos sobre solsticio, equinoccio, inclinación axial y crepúsculo, marca favoritos y guarda una nota fechada de cada observación: fecha, hora, punto de vista, referencia y tiempo.
4. Haz el cuestionario después de una sesión de campo y prueba el desafío interactivo de predecir dónde saldrá el Sol el mes siguiente desde el mismo lugar.
5. Para desarrollar: ejecuta `node tests/run.mjs` antes de confirmar; el CI corre la misma suite en cada push.

### Llevar una crónica estacional
- Fotografía o dibuja el mismo encuadre, a la misma hora, el día 21 de cada mes; la migración de la salida del Sol y las sombras se vuelven evidentes en una hoja de contacto.
- Registra la primera y la última luz, no solo la salida y la puesta: la duración del crepúsculo también es estacional, mayor cerca del solsticio de verano en latitudes altas.
- Anota la fenología junto a la astronomía —primera floración, primera helada, aves migratorias— pero mantén los registros separados: el cielo sigue la inclinación, los seres vivos también siguen el tiempo.
- Nunca mires directamente al Sol, ni en el horizonte; usa referencias, sombras y proyección por orificio. Vístete para la estación que documentas.

### Límites
El agente enseña geometría y observación, no pronóstico. Las horas exactas de salida del Sol dependen de latitud, longitud, altitud, obstáculos en el horizonte y refracción; trata cualquier cifra aislada como una estimación por verificar con tu propia crónica.
