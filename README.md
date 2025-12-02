<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nuestra Lista de Regalos</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Georgia', serif;
            background: linear-gradient(rgba(253, 251, 251, 0.371), rgba(248, 244, 240, 0.92)),
                        url('https://www.xtrafondos.com/wallpapers/campo-de-flores-moradas-6544.jpg') center/cover fixed;
            color: #5a4a42;
            min-height: 100vh;
            position: relative;
            overflow-x: hidden;
        }
        
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                radial-gradient(circle at 20% 30%, rgba(255, 255, 255, 0.3) 0%, transparent 50%),
                radial-gradient(circle at 80% 70%, rgba(255, 235, 240, 0.3) 0%, transparent 50%);
            pointer-events: none;
            z-index: 0;
        }

        /* Espacios para imágenes personalizadas - EDITAR AQUÍ */
        .header-bg {
            background-image: url('TU_IMAGEN_HEADER.jpg');
            background-size: cover;
            background-position: center;
            height: 300px;
            position: relative;
        }

        .side-decoration-left {
            background: 
                linear-gradient(to right, rgba(255,255,255,0.7), transparent),
                url('https://www.xtrafondos.com/wallpapers/flores-en-el-bosque-junto-a-montana-10777.jpg') center/cover;
            position: fixed;
            left: 0;
            top: 0;
            width: 200px;
            height: 100%;
            z-index: 0;
        }

        .side-decoration-right {
            background: 
                linear-gradient(to left, rgba(255,255,255,0.7), transparent),
                url('https://www.xtrafondos.com/wallpapers/flores-en-el-bosque-junto-a-montana-10777.jpg') center/cover;
            position: fixed;
            right: 0;
            top: 0;
            width: 200px;
            height: 100%;
            z-index: 0;
            transform: scaleX(-1);
        }

        /* Decoración floral */

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 40px 20px;
            position: relative;
            z-index: 1;
        }

        header {
            text-align: center;
            padding: 60px 20px;
            background: 
                linear-gradient(rgba(255, 255, 255, 0.275), rgba(255, 255, 255, 0.44)),
                url('https://www.xtrafondos.com/wallpapers/mariposas-como-flores-7829.jpg') center/cover;
            border-radius: 20px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.1);
            margin-bottom: 50px;
            position: relative;
            overflow: hidden;
            border: 2px solid rgba(212, 175, 55, 0.3);
        }

        header::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(to right, transparent, #d4af37, transparent);
        }

        header::after {
            content: '❀';
            position: absolute;
            top: 15px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 28px;
            color: #d4af37;
            opacity: 0.6;
            text-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }

        h1 {
            font-size: 3em;
            color: #3d2f28;
            margin-bottom: 10px;
            font-weight: normal;
            letter-spacing: 2px;
            text-shadow: 1px 1px 2px rgba(255, 255, 255, 0.5);
        }

        .subtitle {
            font-size: 1.3em;
            color: #5a4438;
            font-style: italic;
            margin-top: 15px;
            text-shadow: 1px 1px 2px rgba(255, 255, 255, 0.5);
        }

        .divider {
            width: 100px;
            height: 2px;
            background: linear-gradient(to right, transparent, #d4af37, transparent);
            margin: 20px auto;
        }

        .intro-text {
            font-size: 1.1em;
            line-height: 1.8;
            color: #4a3c33;
            max-width: 700px;
            margin: 30px auto 0;
            text-shadow: 1px 1px 2px rgba(255, 255, 255, 0.5);
        }

        .gifts-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 25px;
            margin-bottom: 50px;
        }

        .special-gift-container {
            grid-column: 1 / -1;
            display: flex;
            justify-content: center;
            margin-top: 30px;
        }

        .special-gift-card {
            width: 100%;
            max-width: 500px;
            background: linear-gradient(135deg, #f5f0ff 0%, #e8d5ff 100%);
            border-radius: 20px;
            padding: 35px;
            box-shadow: 0 10px 40px rgba(138, 43, 226, 0.3);
            border: 3px solid #9370db;
            text-align: center;
        }

        .gift-card {
            background: linear-gradient(135deg, rgba(255, 255, 255, 0.95) 0%, rgba(243, 232, 255, 0.9) 50%, rgba(255, 255, 255, 0.95) 100%);
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 5px 20px rgba(138, 43, 226, 0.15);
            transition: all 0.3s ease;
            border: 2px solid rgba(147, 112, 219, 0.3);
            position: relative;
            overflow: hidden;
        }

        .gift-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at 30% 20%, rgba(147, 112, 219, 0.1) 0%, transparent 50%),
                        radial-gradient(circle at 70% 80%, rgba(186, 85, 211, 0.1) 0%, transparent 50%);
            pointer-events: none;
            z-index: 0;
        }

        .gift-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 30px rgba(138, 43, 226, 0.25);
            border-color: #9370db;
        }

        .gift-card.selected {
            background: linear-gradient(135deg, #f0f0f0 0%, #e8e8e8 100%);
            opacity: 0.7;
        }

        .gift-card.selected::after {
            content: '✓';
            position: absolute;
            top: 10px;
            right: 15px;
            font-size: 40px;
            color: #4CAF50;
            z-index: 2;
        }

        .gift-content {
            position: relative;
            z-index: 1;
        }

        .gift-name {
            font-size: 1.4em;
            color: #5a4a42;
            margin-bottom: 15px;
            font-weight: bold;
        }

        .gift-status {
            font-size: 0.95em;
            color: #888;
            margin-bottom: 15px;
            font-style: italic;
        }

        .gift-status.selected-status {
            color: #4CAF50;
            font-weight: bold;
        }

        .select-btn {
            background: linear-gradient(135deg, #6a0dad 0%, #4b0082 100%);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1em;
            font-family: 'Georgia', serif;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(106, 13, 173, 0.4);
        }

        .select-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 6px 20px rgba(106, 13, 173, 0.6);
            background: linear-gradient(135deg, #7b1fa2 0%, #5e35b1 100%);
        }

        .select-btn:disabled {
            background: #ccc;
            cursor: not-allowed;
            transform: none;
            box-shadow: none;
        }

        /* Modal */
        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.6);
            backdrop-filter: blur(5px);
        }

        .modal-content {
            background: white;
            margin: 10% auto;
            padding: 40px;
            border-radius: 20px;
            max-width: 500px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            position: relative;
            animation: slideDown 0.3s ease;
        }

        @keyframes slideDown {
            from {
                transform: translateY(-50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .modal-header {
            text-align: center;
            margin-bottom: 30px;
        }

        .modal-header h2 {
            color: #8b7355;
            font-size: 2em;
            margin-bottom: 10px;
        }

        .close {
            position: absolute;
            right: 20px;
            top: 20px;
            font-size: 28px;
            font-weight: bold;
            color: #aaa;
            cursor: pointer;
            transition: color 0.3s;
        }

        .close:hover {
            color: #000;
        }

        .form-group {
            margin-bottom: 25px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: #5a4a42;
            font-weight: bold;
        }

        .form-group input {
            width: 100%;
            padding: 12px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 1em;
            font-family: 'Georgia', serif;
            transition: border-color 0.3s;
        }

        .form-group input:focus {
            outline: none;
            border-color: #9370db;
        }

        .submit-btn {
            background: linear-gradient(135deg, #6a0dad 0%, #4b0082 100%);
            color: white;
            border: none;
            padding: 15px 40px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1.1em;
            font-family: 'Georgia', serif;
            width: 100%;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(106, 13, 173, 0.4);
        }

        .submit-btn:hover {
            transform: scale(1.02);
            box-shadow: 0 6px 20px rgba(106, 13, 173, 0.6);
            background: linear-gradient(135deg, #7b1fa2 0%, #5e35b1 100%);
        }

        .admin-link {
            text-align: center;
            margin-top: 50px;
            padding: 20px;
        }

        .admin-link a {
            color: #8b7355;
            text-decoration: none;
            font-size: 0.9em;
            opacity: 0.6;
            transition: opacity 0.3s;
        }

        .admin-link a:hover {
            opacity: 1;
        }

        footer {
            text-align: center;
            padding: 60px 20px;
            color: #a0826d;
            font-style: italic;
            background: 
                linear-gradient(rgba(255,255,255,0.85), rgba(255,255,255,0.85)),
                url('https://images.unsplash.com/photo-1522673607200-164d1b6ce486?w=1200&q=80') center/cover;
            border-radius: 20px;
            margin-top: 40px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
        }
        
        footer p {
            font-size: 1.3em;
            text-shadow: 0 1px 2px rgba(255,255,255,0.8);
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 2em;
            }
            
            .gifts-grid {
                grid-template-columns: 1fr;
            }
            
            .side-decoration-left,
            .side-decoration-right {
                display: none;
            }
        }
    </style>
</head>
<body>
    <div class="side-decoration-left"></div>
    <div class="side-decoration-right"></div>

    <div class="container">
        <header>
            <div class="floral-corner floral-top-left"></div>
            <div class="floral-corner floral-top-right"></div>
            <h1>Nuestra Lista de Regalos</h1>
            <div class="divider"></div>
            <p class="subtitle">¡Celebra con nosotros nuestro día especial!</p>
            <p class="intro-text">
                Tu presencia es nuestro mejor regalo, pero si deseas obsequiarnos algo especial, 
                aquí encontrarás una lista de cosas que nos encantarían tener en nuestro nuevo hogar.
            </p>
        </header>

        <div class="gifts-grid" id="giftsGrid"></div>

        <div class="admin-link">
            <a href="#" onclick="showAdminPanel(); return false;">Panel de Administración</a>
        </div>

        <footer>
            <p>❀ Con amor, los novios ❀</p>
        </footer>
    </div>

    <!-- Modal para seleccionar regalo -->
    <div id="giftModal" class="modal">
        <div class="modal-content">
            <span class="close" onclick="closeModal()">&times;</span>
            <div class="modal-header">
                <h2>Seleccionar Regalo</h2>
                <div class="divider"></div>
                <p id="selectedGiftName" style="color: #8b7355; font-size: 1.2em; margin-top: 10px;"></p>
            </div>
            <form id="giftForm" onsubmit="submitGift(event)">
                <div class="form-group">
                    <label for="guestName">Tu Nombre Completo:</label>
                    <input type="text" id="guestName" required placeholder="Ej: María García">
                </div>
                <div class="form-group">
                    <label for="quantity">Cantidad:</label>
                    <input type="number" id="quantity" min="1" value="1" required>
                </div>
                <button type="submit" class="submit-btn">Confirmar Regalo ✿</button>
            </form>
        </div>
    </div>

    <script>
        // ============================================
        // LISTA DE REGALOS - EDITAR AQUÍ LOS 30 REGALOS
        // ============================================
        const GIFTS_LIST = [
            "Juego de Sábanas Queen",
            "Licuadora",
            "Batidora",
            "Juego de Toallas",
            "Cafetera",
            "Juego de Ollas",
            "Microondas",
            "Plancha",
            "Aspiradora",
            "Vajilla 12 piezas",
            "Cubiertos",
            "Juego de Vasos",
            "Lámpara de Mesa",
            "Espejo Decorativo",
            "Cubrecama",
            "Almohadas",
            "Edredón",
            "Cortinas",
            "Tostadora",
            "Arrocera",
            "Sartenes Antiadherentes",
            "Tabla de Picar",
            "Juego de Cuchillos",
            "Organizadores de Cocina",
            "Canastas Decorativas",
            "Reloj de Pared",
            "Cuadros Decorativos",
            "Plantas Decorativas",
            "Difusor de Aromas",
            "Manta Decorativa",
            "Sobre Especial" // Este regalo especial NO se bloquea
        ];

        let selectedGiftIndex = null;
        let giftsData = [];
        let specialGiftSelections = []; // Almacena múltiples selecciones del sobre especial

        // Inicializar datos
        function initializeGifts() {
            const stored = localStorage.getItem('weddingGifts');
            const storedSpecial = localStorage.getItem('specialGiftSelections');
            
            if (stored) {
                giftsData = JSON.parse(stored);
                
                // DETECTAR Y AGREGAR NUEVOS REGALOS
                if (giftsData.length < GIFTS_LIST.length) {
                    for (let i = giftsData.length; i < GIFTS_LIST.length; i++) {
                        giftsData.push({
                            id: i,
                            name: GIFTS_LIST[i],
                            selected: false,
                            selectedBy: null,
                            quantity: null,
                            date: null,
                            isSpecial: GIFTS_LIST[i] === "Sobre Especial"
                        });
                    }
                    saveGifts();
                }
            } else {
                giftsData = GIFTS_LIST.map((name, index) => ({
                    id: index,
                    name: name,
                    selected: false,
                    selectedBy: null,
                    quantity: null,
                    date: null,
                    isSpecial: name === "Sobre Especial"
                }));
                saveGifts();
            }
            
            if (storedSpecial) {
                specialGiftSelections = JSON.parse(storedSpecial);
            }
            
            renderGifts();
        }

        function saveGifts() {
            localStorage.setItem('weddingGifts', JSON.stringify(giftsData));
        }

        function renderGifts() {
            const grid = document.getElementById('giftsGrid');
            grid.innerHTML = '';

            giftsData.forEach((gift, index) => {
                const isSpecialGift = gift.name === "Sobre Especial";
                
                // Si es el sobre especial, lo renderizamos aparte al final
                if (isSpecialGift) {
                    return; // Lo saltamos aquí, lo agregaremos después
                }
                
                const card = document.createElement('div');
                card.className = `gift-card ${gift.selected ? 'selected' : ''}`;
                
                card.innerHTML = `
                    <div class="gift-content">
                        <div class="gift-name">${gift.name}</div>
                        <div class="gift-status ${gift.selected ? 'selected-status' : ''}">
                            ${gift.selected ? 'SELECCIONADO' : 'Disponible'}
                        </div>
                        ${!gift.selected ? `
                            <button class="select-btn" onclick="selectGift(${index})">
                                Seleccionar Regalo ✿
                            </button>
                        ` : ''}
                    </div>
                `;
                
                grid.appendChild(card);
            });
            
            // Ahora agregamos el Sobre Especial centrado al final
            const specialGiftIndex = giftsData.findIndex(g => g.name === "Sobre Especial");
            if (specialGiftIndex !== -1) {
                const selectionCount = specialGiftSelections.length;
                
                const specialContainer = document.createElement('div');
                specialContainer.className = 'special-gift-container';
                
                specialContainer.innerHTML = `
                    <div class="special-gift-card">
                        <div class="gift-name" style="font-size: 1.8em; color: #6a0dad;">💝 Sobre Especial 💝</div>
                        <div class="divider"></div>
                        <div class="gift-status" style="color: #8b4789; font-weight: bold; font-size: 1.2em; margin: 15px 0;">
                            Siempre Disponible
                        </div>
                        <div style="font-size: 1em; color: #666; margin: 15px 0;">
                            ${selectionCount > 0 ? `✨ ${selectionCount} persona${selectionCount > 1 ? 's han' : ' ha'} seleccionado este regalo ✨` : '🎁 Sé el primero en seleccionar 🎁'}
                        </div>
                        <button class="select-btn" onclick="selectGift(${specialGiftIndex})" style="background: linear-gradient(135deg, #9370db 0%, #8a2be2 100%); font-size: 1.1em; padding: 15px 40px; box-shadow: 0 4px 15px rgba(147, 112, 219, 0.5);">
                            Seleccionar Sobre ✿
                        </button>
                    </div>
                `;
                
                grid.appendChild(specialContainer);
            }
        }

        function selectGift(index) {
            selectedGiftIndex = index;
            document.getElementById('selectedGiftName').textContent = giftsData[index].name;
            document.getElementById('giftModal').style.display = 'block';
            document.getElementById('guestName').value = '';
            document.getElementById('quantity').value = '1';
        }

        function closeModal() {
            document.getElementById('giftModal').style.display = 'none';
            selectedGiftIndex = null;
        }

        function submitGift(event) {
            event.preventDefault();
            
            const guestName = document.getElementById('guestName').value.trim();
            const quantity = parseInt(document.getElementById('quantity').value);

            if (selectedGiftIndex !== null && guestName && quantity > 0) {
                const isSpecialGift = giftsData[selectedGiftIndex].name === "Sobre Especial";
                
                if (isSpecialGift) {
                    // Para el sobre especial, agregamos a la lista sin bloquear
                    specialGiftSelections.push({
                        selectedBy: guestName,
                        quantity: quantity,
                        date: new Date().toISOString()
                    });
                    localStorage.setItem('specialGiftSelections', JSON.stringify(specialGiftSelections));
                } else {
                    // Para regalos normales, bloqueamos
                    giftsData[selectedGiftIndex].selected = true;
                    giftsData[selectedGiftIndex].selectedBy = guestName;
                    giftsData[selectedGiftIndex].quantity = quantity;
                    giftsData[selectedGiftIndex].date = new Date().toISOString();
                }
                
                saveGifts();
                renderGifts();
                closeModal();
                
                alert('¡Gracias por tu regalo! Los novios están muy agradecidos ❀');
            }
        }

        // Panel de administración
        function showAdminPanel() {
            const password = prompt('Contraseña de administrador:');
            if (password === 'admin123') { // CAMBIAR ESTA CONTRASEÑA
                showAdminData();
            } else if (password !== null) {
                alert('Contraseña incorrecta');
            }
        }

        function showAdminData() {
            const selected = giftsData.filter(g => g.selected);
            
            let report = '=== REGALOS SELECCIONADOS ===\n\n';
            selected.forEach(gift => {
                report += `Regalo: ${gift.name}\n`;
                report += `Seleccionado por: ${gift.selectedBy}\n`;
                report += `Cantidad: ${gift.quantity}\n`;
                report += `Fecha: ${new Date(gift.date).toLocaleString()}\n`;
                report += '-------------------\n';
            });
            
            // Agregar información del Sobre Especial
            if (specialGiftSelections.length > 0) {
                report += '\n=== SOBRE ESPECIAL (Múltiples Selecciones) ===\n\n';
                specialGiftSelections.forEach((selection, index) => {
                    report += `#${index + 1} - ${selection.selectedBy}\n`;
                    report += `Cantidad: ${selection.quantity}\n`;
                    report += `Fecha: ${new Date(selection.date).toLocaleString()}\n`;
                    report += '-------------------\n';
                });
            }
            
            report += `\nTotal seleccionados: ${selected.length} de ${giftsData.length}\n`;
            report += `Disponibles: ${giftsData.length - selected.length}\n`;
            report += `Sobres especiales: ${specialGiftSelections.length}`;
            
            // Crear menú de opciones
            const action = prompt(
                report + 
                '\n\n=== OPCIONES ===\n' +
                '1 - Exportar a CSV\n' +
                '2 - BORRAR TODOS LOS DATOS (resetear)\n' +
                '3 - Cerrar\n\n' +
                'Ingresa el número de la opción:'
            );
            
            if (action === '1') {
                exportToCSV();
            } else if (action === '2') {
                resetAllData();
            }
        }

        function resetAllData() {
            const confirmation = confirm(
                '⚠️ ADVERTENCIA ⚠️\n\n' +
                'Esto borrará TODOS los datos de regalos seleccionados.\n' +
                'Esta acción NO se puede deshacer.\n\n' +
                '¿Estás seguro de que deseas continuar?'
            );
            
            if (confirmation) {
                const doubleCheck = prompt('Escribe "CONFIRMAR" para borrar todos los datos:');
                if (doubleCheck === 'CONFIRMAR') {
                    localStorage.removeItem('weddingGifts');
                    localStorage.removeItem('specialGiftSelections');
                    alert('✅ Todos los datos han sido eliminados. La página se recargará.');
                    location.reload();
                } else {
                    alert('Operación cancelada.');
                }
            }
        }

        function exportToCSV() {
            let csv = 'Regalo,Seleccionado por,Cantidad,Fecha,Estado\n';
            
            giftsData.forEach(gift => {
                if (gift.name !== "Sobre Especial") {
                    csv += `"${gift.name}",`;
                    csv += `"${gift.selectedBy || 'N/A'}",`;
                    csv += `"${gift.quantity || 'N/A'}",`;
                    csv += `"${gift.date ? new Date(gift.date).toLocaleString() : 'N/A'}",`;
                    csv += `"${gift.selected ? 'SELECCIONADO' : 'Disponible'}"\n`;
                }
            });
            
            // Agregar todas las selecciones del Sobre Especial
            specialGiftSelections.forEach((selection, index) => {
                csv += `"Sobre Especial #${index + 1}",`;
                csv += `"${selection.selectedBy}",`;
                csv += `"${selection.quantity}",`;
                csv += `"${new Date(selection.date).toLocaleString()}",`;
                csv += `"SELECCIONADO"\n`;
            });
            
            const blob = new Blob([csv], { type: 'text/csv' });
            const url = window.URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'lista_regalos_boda.csv';
            a.click();
        }

        // Cerrar modal al hacer clic fuera
        window.onclick = function(event) {
            const modal = document.getElementById('giftModal');
            if (event.target === modal) {
                closeModal();
            }
        }

        // Inicializar al cargar la página
        initializeGifts();
    </script>
</body>
</html>
