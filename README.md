<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ChinaAutoImport - Таможенное оформление автомобилей из Китая</title>
    <style>
        /* Все ваши существующие стили остаются */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f8f9fa;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        header {
            background: linear-gradient(135deg, #2c3e50, #34495e);
            color: white;
            padding: 1rem 0;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: #e74c3c;
        }

        .nav ul {
            display: flex;
            list-style: none;
        }

        .nav a {
            color: white;
            text-decoration: none;
            padding: 0.5rem 1rem;
            margin: 0 0.5rem;
            border-radius: 4px;
            transition: background-color 0.3s;
        }

        .nav a:hover, .nav a.active {
            background-color: #e74c3c;
        }

        .hero {
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), 
                        url('https://images.unsplash.com/photo-1592198084033-aade902d1aae?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
            padding: 6rem 0;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        .btn {
            display: inline-block;
            background: #e74c3c;
            color: white;
            padding: 12px 30px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            transition: background-color 0.3s;
            border: none;
            cursor: pointer;
            font-size: 1rem;
        }

        .btn:hover {
            background: #c0392b;
        }

        .btn:disabled {
            background: #95a5a6;
            cursor: not-allowed;
        }

        section {
            padding: 4rem 0;
        }

        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            color: #2c3e50;
        }

        .section-title h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .section-title p {
            color: #7f8c8d;
            font-size: 1.1rem;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            text-align: center;
            transition: transform 0.3s;
        }

        .service-card:hover {
            transform: translateY(-5px);
        }

        .service-icon {
            font-size: 3rem;
            color: #e74c3c;
            margin-bottom: 1rem;
        }

        .service-card h3 {
            margin-bottom: 1rem;
            color: #2c3e50;
        }

        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.5);
            animation: fadeIn 0.3s;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .modal-content {
            background-color: white;
            margin: 5% auto;
            padding: 0;
            border-radius: 10px;
            width: 90%;
            max-width: 600px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            animation: slideIn 0.3s;
            position: relative;
        }

        @keyframes slideIn {
            from { transform: translateY(-50px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        .modal-header {
            background: linear-gradient(135deg, #2c3e50, #34495e);
            color: white;
            padding: 1.5rem 2rem;
            border-radius: 10px 10px 0 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .modal-header h2 {
            margin: 0;
            font-size: 1.5rem;
        }

        .close {
            color: white;
            font-size: 2rem;
            font-weight: bold;
            cursor: pointer;
            line-height: 1;
            transition: color 0.3s;
        }

        .close:hover {
            color: #e74c3c;
        }

        .modal-body {
            padding: 2rem;
        }

        /* Стили формы */
        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: bold;
            color: #2c3e50;
        }

        .form-group input {
            width: 100%;
            padding: 12px;
            border: 2px solid #ecf0f1;
            border-radius: 5px;
            font-size: 1rem;
            transition: border-color 0.3s;
            font-family: inherit;
        }

        .form-group input:focus {
            outline: none;
            border-color: #e74c3c;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
        }

        /* Загрузка файлов */
        .file-upload {
            border: 2px dashed #bdc3c7;
            border-radius: 5px;
            padding: 1.5rem;
            text-align: center;
            transition: border-color 0.3s;
            margin-bottom: 1rem;
        }

        .file-upload:hover {
            border-color: #e74c3c;
        }

        .file-upload.dragover {
            border-color: #e74c3c;
            background-color: #f8f9fa;
        }

        .file-upload input[type="file"] {
            display: none;
        }

        .file-upload-label {
            display: block;
            cursor: pointer;
            color: #7f8c8d;
            font-size: 1rem;
        }

        .file-upload-label:hover {
            color: #e74c3c;
        }

        .file-list {
            margin-top: 1rem;
            text-align: left;
        }

        .file-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0.5rem;
            background: #f8f9fa;
            border-radius: 3px;
            margin-bottom: 0.5rem;
            font-size: 0.9rem;
        }

        .remove-file {
            color: #e74c3c;
            cursor: pointer;
            font-weight: bold;
            padding: 0 5px;
        }

        .form-actions {
            display: flex;
            gap: 1rem;
            justify-content: flex-end;
            margin-top: 2rem;
        }

        .btn-secondary {
            background: #95a5a6;
        }

        .btn-secondary:hover {
            background: #7f8c8d;
        }

        .success-message {
            background: #d4edda;
            color: #155724;
            padding: 1rem;
            border-radius: 5px;
            margin-bottom: 1rem;
            display: none;
        }

        .error-message {
            background: #f8d7da;
            color: #721c24;
            padding: 1rem;
            border-radius: 5px;
            margin-bottom: 1rem;
            display: none;
        }

        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255,255,255,.3);
            border-radius: 50%;
            border-top-color: #fff;
            animation: spin 1s ease-in-out infinite;
            margin-right: 10px;
            vertical-align: middle;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        footer {
            background: #2c3e50;
            color: white;
            text-align: center;
            padding: 2rem 0;
            margin-top: 4rem;
        }

        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }

            .nav ul {
                margin-top: 1rem;
                flex-wrap: wrap;
                justify-content: center;
            }

            .hero h1 {
                font-size: 2rem;
            }

            .form-row {
                grid-template-columns: 1fr;
            }

            .modal-content {
                margin: 10% auto;
                width: 95%;
            }

            .form-actions {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <!-- Шапка -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">ChinaAutoImport</div>
                <nav class="nav">
                    <ul>
                        <li><a href="#home" class="active">Главная</a></li>
                        <li><a href="#about">О компании</a></li>
                        <li><a href="#contact">Контакты</a></li>
                        <li><a href="#" id="openFormBtn">Оставить заявку</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- Главная страница -->
    <section id="home">
        <!-- Герой секция -->
        <div class="hero">
            <div class="container">
                <h1>Таможенное оформление автомобилей из Китая</h1>
                <p>Профессиональное сопровождение импорта автомобилей с полным таможенным оформлением и юридической поддержкой</p>
                <button class="btn" id="heroFormBtn">Оставить заявку</button>
            </div>
        </div>

        <!-- Услуги -->
        <div class="container">
            <div class="section-title">
                <h2>Наши услуги</h2>
                <p>Комплексный подход к импорту автомобилей из Китая</p>
            </div>
            
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">🚗</div>
                    <h3>Импорт авто из Китая</h3>
                    <p>Полный цикл услуг по подбору и покупке автомобилей у китайских производителей и дилеров</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">📋</div>
                    <h3>Таможенное сопровождение</h3>
                    <p>Профессиональное оформление на таможне с минимальными сроками и оптимальной стоимостью</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">📄</div>
                    <h3>Помощь с документами</h3>
                    <p>Подготовка полного пакета документов для легализации автомобиля на территории РФ</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Модальное окно с формой -->
    <div id="applicationModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Оставить заявку</h2>
                <span class="close">&times;</span>
            </div>
            <div class="modal-body">
                <div class="success-message" id="successMessage">
                    ✅ Заявка успешно отправлена! Мы свяжемся с вами в ближайшее время.
                </div>
                <div class="error-message" id="errorMessage">
                    ❌ Произошла ошибка при отправке формы. Пожалуйста, попробуйте еще раз или свяжитесь с нами по телефону.
                </div>
                
                <form id="applicationForm">
                    <div class="form-row">
                        <div class="form-group">
                            <label for="firstName">Имя *</label>
                            <input type="text" id="firstName" name="firstName" required>
                        </div>
                        <div class="form-group">
                            <label for="lastName">Фамилия *</label>
                            <input type="text" id="lastName" name="lastName" required>
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label for="email">Email *</label>
                        <input type="email" id="email" name="email" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="phone">Номер телефона *</label>
                        <input type="tel" id="phone" name="phone" required placeholder="+7 (XXX) XXX-XX-XX">
                    </div>

                    <div class="form-group">
                        <label>Загрузка документов (максимум 3 файла)</label>
                        <div class="file-upload" id="fileUploadArea">
                            <label for="fileInput" class="file-upload-label">
                                📎 Нажмите для выбора файлов или перетащите их сюда
                            </label>
                            <input type="file" id="fileInput" multiple accept=".jpg,.jpeg,.png,.pdf,.doc,.docx" name="documents">
                            <div class="file-list" id="fileList"></div>
                        </div>
                        <small>Поддерживаемые форматы: JPG, PNG, PDF, DOC (макс. 10MB каждый)</small>
                    </div>

                    <div class="form-actions">
                        <button type="button" class="btn btn-secondary" id="cancelBtn">Отмена</button>
                        <button type="submit" class="btn" id="submitBtn">Отправить заявку</button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <script>
        // Элементы модального окна
        const modal = document.getElementById('applicationModal');
        const openFormBtn = document.getElementById('openFormBtn');
        const heroFormBtn = document.getElementById('heroFormBtn');
        const closeBtn = document.querySelector('.close');
        const cancelBtn = document.getElementById('cancelBtn');
        const form = document.getElementById('applicationForm');
        const fileInput = document.getElementById('fileInput');
        const fileList = document.getElementById('fileList');
        const fileUploadArea = document.getElementById('fileUploadArea');
        const submitBtn = document.getElementById('submitBtn');
        const successMessage = document.getElementById('successMessage');
        const errorMessage = document.getElementById('errorMessage');

        // Массив для хранения выбранных файлов
        let selectedFiles = [];

        // Открытие модального окна
        function openModal() {
            modal.style.display = 'block';
            document.body.style.overflow = 'hidden';
            hideMessages();
        }

        // Закрытие модального окна
        function closeModal() {
            modal.style.display = 'none';
            document.body.style.overflow = 'auto';
            resetForm();
        }

        // Сброс формы
        function resetForm() {
            form.reset();
            selectedFiles = [];
            updateFileList();
            hideMessages();
        }

        // Скрыть сообщения
        function hideMessages() {
            successMessage.style.display = 'none';
            errorMessage.style.display = 'none';
        }

        // Показать успешное сообщение
        function showSuccess() {
            successMessage.style.display = 'block';
            errorMessage.style.display = 'none';
        }

        // Показать сообщение об ошибке
        function showError() {
            successMessage.style.display = 'none';
            errorMessage.style.display = 'block';
        }

        // Обновление списка файлов
        function updateFileList() {
            fileList.innerHTML = '';
            selectedFiles.forEach((file, index) => {
                const fileItem = document.createElement('div');
                fileItem.className = 'file-item';
                fileItem.innerHTML = `
                    <span>${file.name} (${formatFileSize(file.size)})</span>
                    <span class="remove-file" onclick="removeFile(${index})">✕</span>
                `;
                fileList.appendChild(fileItem);
            });
        }

        // Форматирование размера файла
        function formatFileSize(bytes) {
            if (bytes === 0) return '0 Bytes';
            const k = 1024;
            const sizes = ['Bytes', 'KB', 'MB', 'GB'];
            const i = Math.floor(Math.log(bytes) / Math.log(k));
            return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i];
        }

        // Удаление файла
        function removeFile(index) {
            selectedFiles.splice(index, 1);
            updateFileList();
        }

        // Обработчик выбора файлов
        fileInput.addEventListener('change', function(e) {
            const files = Array.from(e.target.files);
            
            if (selectedFiles.length + files.length > 3) {
                alert('Можно загрузить не более 3 файлов');
                return;
            }

            for (let file of files) {
                if (file.size > 10 * 1024 * 1024) {
                    alert(`Файл "${file.name}" слишком большой. Максимальный размер: 10MB`);
                    return;
                }
            }

            selectedFiles = [...selectedFiles, ...files];
            updateFileList();
        });

        // Drag and Drop для файлов
        fileUploadArea.addEventListener('dragover', function(e) {
            e.preventDefault();
            this.classList.add('dragover');
        });

        fileUploadArea.addEventListener('dragleave', function(e) {
            e.preventDefault();
            this.classList.remove('dragover');
        });

        fileUploadArea.addEventListener('drop', function(e) {
            e.preventDefault();
            this.classList.remove('dragover');
            
            const files = Array.from(e.dataTransfer.files);
            if (files.length > 0) {
                fileInput.files = e.dataTransfer.files;
                fileInput.dispatchEvent(new Event('change'));
            }
        });

function readFileAsBase64(file) {
    return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = () => resolve(reader.result.split(',')[1]);
        reader.onerror = reject;
        reader.readAsDataURL(file);
    });
}

form.addEventListener('submit', async function(e) {
    e.preventDefault();
    const originalText = submitBtn.textContent;

    submitBtn.innerHTML = '<span class="loading"></span>Отправка...';
    submitBtn.disabled = true;
    hideMessages();

    try {
        const formData = new FormData();
        formData.append('firstName', document.getElementById('firstName').value);
        formData.append('lastName', document.getElementById('lastName').value);
        formData.append('email', document.getElementById('email').value);
        formData.append('phone', document.getElementById('phone').value);

        for (let i = 0; i < selectedFiles.length; i++) {
            const file = selectedFiles[i];
            const base64 = await readFileAsBase64(file);
            formData.append(`filename_${i}`, file.name);
            formData.append(`filedata_${i}`, base64);
        }

        const response = await fetch('https://script.google.com/macros/s/AKfycbyqE1jZ3DZ48iETquptWWw7ZCcPzYlrnYkE3jN7NH_ro42NeMNQOBAkSnWgi8SEclsIHQ/exec', {
            method: 'POST',
            body: formData
        });

        if (response.ok) {
            showSuccess();
            setTimeout(() => closeModal(), 3000);
        } else {
            throw new Error('Ошибка отправки формы');
        }
    } catch (error) {
        console.error('Ошибка:', error);
        showError();
    } finally {
        submitBtn.textContent = originalText;
        submitBtn.disabled = false;
    }
});


        // Маска для телефона
        document.getElementById('phone').addEventListener('input', function(e) {
            let value = e.target.value.replace(/\D/g, '');
            
            if (value.startsWith('7')) {
                value = value.substring(1);
            }
            
            if (value.length > 0) {
                value = '+7 (' + value;
                
                if (value.length > 7) {
                    value = value.substring(0, 7) + ') ' + value.substring(7);
                }
                if (value.length > 12) {
                    value = value.substring(0, 12) + '-' + value.substring(12);
                }
                if (value.length > 15) {
                    value = value.substring(0, 15) + '-' + value.substring(15);
                }
            }
            
            e.target.value = value;
        });

        // События
        openFormBtn.addEventListener('click', openModal);
        heroFormBtn.addEventListener('click', openModal);
        closeBtn.addEventListener('click', closeModal);
        cancelBtn.addEventListener('click', closeModal);

        // Закрытие при клике вне модального окна
        window.addEventListener('click', function(e) {
            if (e.target === modal) {
                closeModal();
            }
        });

        // Закрытие по ESC
        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape' && modal.style.display === 'block') {
                closeModal();
            }
        });
    </script>
</body>
</html>
