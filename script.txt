const canciones = [
  {
    nombre: "antiheroe",
    archivo: "audio/antiheroe.mp3",
    letra: `Sin letra(aún).`,
    curiosidad: "esta cancion nacio desde sentimientos de odio a una persona. Se termino volviendo en algo más que nada, nostalgico."
  },
  {
    nombre: "feliz_navidad",
    archivo: "audio/feliz_navidad.mp3",
    letra: `n/a`,
    curiosidad: "originalmente seria cover xd."
  },
  {
    nombre: "luces",
    archivo: "audio/luces.mp3",
    letra: `n/a`,
    curiosidad: "es un instrumental que hice para alguien especial."
  }
];

const playlist = document.querySelector(".playlist");
const audioPlayer = document.querySelector(".audio-player");
const disc = document.querySelector(".disc");
const progreso = document.querySelector(".progreso");
const tiempo = document.querySelector(".tiempo");
const nombre = document.querySelector(".track-name");
const descargar = document.querySelector(".descargar");
const letraTitulo = document.getElementById("letra-titulo");
const letraTexto = document.getElementById("letra-texto");
const curiosidadTexto = document.getElementById("curiosidad-texto");
const bgMusic = document.querySelector(".bg-music");
const sonidoInicio = document.querySelector(".sonido-inicio");
const glitchSound = document.querySelector(".glitch-sound");
const pantallaCarga = document.getElementById("pantalla-carga");
const guestbookForm = document.getElementById("guestbook-form");
const gbName = document.getElementById("gb-name");
const gbMessage = document.getElementById("gb-message");
const gbEntries = document.getElementById("guestbook-entries");

let trackActiva = null;
let bgIniciado = false;
let glitchTimer = null;

function formatoTiempo(segundos) {
  if (!isFinite(segundos) || segundos < 0) return "00:00";
  const min = Math.floor(segundos / 60);
  const sec = Math.floor(segundos % 60);
  return `${String(min).padStart(2, "0")}:${String(sec).padStart(2, "0")}`;
}

function reproducirGlitch() {
  if (!glitchSound) return;
  try {
    glitchSound.currentTime = 0;
    const promesa = glitchSound.play();
    if (promesa && typeof promesa.catch === "function") {
      promesa.catch(() => {});
    }
  } catch (_) {}
}

function activarGlitchVisual() {
  document.body.classList.add("glitch-flash");
  clearTimeout(glitchTimer);
  glitchTimer = setTimeout(() => {
    document.body.classList.remove("glitch-flash");
  }, 160);
}

function mostrar(id) {
  document.querySelectorAll(".seccion").forEach(sec => sec.classList.add("oculto"));
  const seccion = document.getElementById(id);
  if (seccion) seccion.classList.remove("oculto");

  reproducirGlitch();
  activarGlitchVisual();
}

function crearTrack(cancion, index) {
  const div = document.createElement("div");
  div.className = "track-item";
  div.dataset.index = index;
  div.dataset.src = cancion.archivo;
  div.dataset.nombre = cancion.nombre;
  div.dataset.letra = cancion.letra;
  div.dataset.curiosidad = cancion.curiosidad;
  div.textContent = cancion.nombre;
  return div;
}

function marcarTrackActiva(elemento) {
  document.querySelectorAll(".track-item").forEach(t => t.classList.remove("activo"));
  if (elemento) elemento.classList.add("activo");
}

function actualizarPanelCancion(cancion, src) {
  nombre.textContent = cancion.nombre;
  descargar.href = src;
  descargar.setAttribute("download", `${cancion.nombre}.mp3`);
  letraTitulo.textContent = cancion.nombre;
  letraTexto.textContent = cancion.letra;
  curiosidadTexto.textContent = cancion.curiosidad;
}

function actualizarBotonPlay() {
  const playBtn = document.querySelector(".play");
  if (!playBtn) return;
  playBtn.textContent = audioPlayer.paused ? "▶" : "⏸";
}

function detenerReproductor() {
  audioPlayer.pause();
  audioPlayer.currentTime = 0;
  disc.classList.remove("spin");
  progreso.value = 0;
  tiempo.textContent = "00:00 / 00:00";
  actualizarBotonPlay();
  trackActiva = null;
}

function reproducirTrack(index) {
  const cancion = canciones[index];
  if (!cancion) return;

  const src = cancion.archivo;
  const srcActual = audioPlayer.getAttribute("src") || "";
  const esMismaCancion = srcActual.includes(src);

  if (esMismaCancion && !audioPlayer.paused) {
    audioPlayer.pause();
    disc.classList.remove("spin");
    actualizarBotonPlay();
    return;
  }

  if (!esMismaCancion) {
    audioPlayer.src = src;
    actualizarPanelCancion(cancion, src);
  }

  audioPlayer.play().then(() => {
    disc.classList.add("spin");
    actualizarBotonPlay();
    trackActiva = index;
  }).catch(() => {});
}

function renderPlaylist() {
  playlist.innerHTML = "";

  canciones.forEach((cancion, index) => {
    const item = crearTrack(cancion, index);
    item.addEventListener("click", () => {
      marcarTrackActiva(item);
      reproducirTrack(index);
    });
    playlist.appendChild(item);
  });
}

function configurarControles() {
  const playBtn = document.querySelector(".play");
  const stopBtn = document.querySelector(".stop");

  if (playBtn) {
    playBtn.addEventListener("click", () => {
      if (!audioPlayer.src) {
        const primero = document.querySelector('.track-item[data-index="0"]');
        if (primero) primero.click();
        return;
      }

      if (audioPlayer.paused) {
        audioPlayer.play().then(() => {
          disc.classList.add("spin");
          actualizarBotonPlay();
        }).catch(() => {});
      } else {
        audioPlayer.pause();
        disc.classList.remove("spin");
        actualizarBotonPlay();
      }
    });
  }

  if (stopBtn) {
    stopBtn.addEventListener("click", () => {
      detenerReproductor();
    });
  }

  audioPlayer.addEventListener("loadedmetadata", () => {
    tiempo.textContent = `00:00 / ${formatoTiempo(audioPlayer.duration)}`;
  });

  audioPlayer.addEventListener("timeupdate", () => {
    if (!audioPlayer.duration || isNaN(audioPlayer.duration)) return;
    progreso.value = (audioPlayer.currentTime / audioPlayer.duration) * 100;
    tiempo.textContent = `${formatoTiempo(audioPlayer.currentTime)} / ${formatoTiempo(audioPlayer.duration)}`;
  });

  progreso.addEventListener("input", () => {
    if (audioPlayer.duration && !isNaN(audioPlayer.duration)) {
      audioPlayer.currentTime = (progreso.value / 100) * audioPlayer.duration;
    }
  });

  audioPlayer.addEventListener("play", () => {
    disc.classList.add("spin");
    actualizarBotonPlay();

    if (bgMusic && !bgMusic.paused) {
      bgMusic.pause();
    }
  });

  audioPlayer.addEventListener("pause", () => {
    disc.classList.remove("spin");
    actualizarBotonPlay();

    if (bgMusic && bgIniciado && bgMusic.paused) {
      bgMusic.play().catch(() => {});
    }
  });

  audioPlayer.addEventListener("ended", () => {
    disc.classList.remove("spin");
    actualizarBotonPlay();
    progreso.value = 0;

    if (audioPlayer.duration && !isNaN(audioPlayer.duration)) {
      tiempo.textContent = `00:00 / ${formatoTiempo(audioPlayer.duration)}`;
    }

    if (bgMusic && bgIniciado && bgMusic.paused) {
      bgMusic.play().catch(() => {});
    }
  });
}

function leerEntradasGuardadas() {
  const saved = localStorage.getItem("defectuoso_guestbook");
  if (!saved) return [];

  try {
    const data = JSON.parse(saved);
    return Array.isArray(data) ? data : [];
  } catch {
    return [];
  }
}

function cargarGuestbook() {
  const entries = leerEntradasGuardadas();
  gbEntries.innerHTML = "";

  entries.slice().reverse().forEach(entry => {
    const card = document.createElement("div");
    card.className = "guestbook-entry";
    card.innerHTML = `
      <div class="meta">${entry.name} · ${entry.date}</div>
      <div class="msg">${entry.message}</div>
    `;
    gbEntries.appendChild(card);
  });
}

function guardarEntrada(name, message) {
  const entries = leerEntradasGuardadas();

  entries.push({
    name,
    message,
    date: new Date().toLocaleDateString("es-MX", {
      year: "numeric",
      month: "short",
      day: "numeric"
    })
  });

  localStorage.setItem("defectuoso_guestbook", JSON.stringify(entries));
  cargarGuestbook();
}

if (guestbookForm) {
  guestbookForm.addEventListener("submit", (e) => {
    e.preventDefault();

    const name = gbName.value.trim();
    const message = gbMessage.value.trim();

    if (!name || !message) return;

    guardarEntrada(name, message);
    gbName.value = "";
    gbMessage.value = "";
  });
}

function iniciarSonidoInicio() {
  if (bgIniciado) return;
  bgIniciado = true;

  if (sonidoInicio) {
    sonidoInicio.volume = 0.6;
    sonidoInicio.play().catch(() => {});
  }

  if (bgMusic) {
    bgMusic.volume = 0.4;
    bgMusic.play().catch(() => {});
  }
}

function init() {
  renderPlaylist();
  configurarControles();
  cargarGuestbook();

  if (canciones[0]) {
    const primera = document.querySelector('.track-item[data-index="0"]');
    if (primera) {
      marcarTrackActiva(primera);
      actualizarPanelCancion(canciones[0], canciones[0].archivo);
    }
  }

  setTimeout(() => {
    if (pantallaCarga) pantallaCarga.classList.add("oculta");
    setTimeout(() => {
      if (pantallaCarga) pantallaCarga.style.display = "none";
    }, 850);
  }, 1800);
}

window.addEventListener("load", init);

document.addEventListener("pointerdown", iniciarSonidoInicio, { once: true });
document.addEventListener("keydown", iniciarSonidoInicio, { once: true });
document.addEventListener("touchstart", iniciarSonidoInicio, { once: true });

const supabaseUrl = "https://duqojrkazppzqizjiaxb.supabase.co";
const supabaseKey = "sb_publishable_E9MRGCsy4I6iCxW7DfItoA_yONxB2Kc";

const supabase = window.supabase.createClient(supabaseUrl, supabaseKey);