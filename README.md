<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RDV Consultoría Metodológica | Excelencia Académica</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --azul-marino: #0f2a47;
            --azul-logo: #1a3a5c;
            --dorado: #b8941f;
            --dorado-claro: #d4af37;
            --dorado-suave: #e6c875;
            --crema: #faf8f3;
            --blanco: #ffffff;
            --gris-texto: #3d4f5f;
            --gris-claro: #f5f5f0;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            color: var(--gris-texto);
            line-height: 1.6;
            overflow-x: hidden;
            background: var(--crema);
        }

        h1, h2, h3, h4 {
            font-family: 'Playfair Display', serif;
            color: var(--azul-marino);
            font-weight: 600;
        }

        /* Header */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.98);
            backdrop-filter: blur(10px);
            z-index: 1000;
            box-shadow: 0 2px 20px rgba(15, 42, 71, 0.08);
            transition: all 0.3s ease;
            border-bottom: 1px solid rgba(184, 148, 31, 0.1);
        }

        nav {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0.8rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo-container {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .logo-img {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            object-fit: contain;
            filter: drop-shadow(0 2px 4px rgba(0,0,0,0.1));
        }

        .logo-text-container {
            display: flex;
            flex-direction: column;
        }

        .logo-text {
            font-family: 'Playfair Display', serif;
            font-size: 1.6rem;
            color: var(--azul-marino);
            font-weight: 700;
            letter-spacing: 2px;
            line-height: 1;
        }

        .logo-sub {
            font-size: 0.65rem;
            color: var(--dorado);
            text-transform: uppercase;
            letter-spacing: 3px;
            font-weight: 600;
            margin-top: 2px;
        }

        .nav-links {
            display: flex;
            gap: 2.5rem;
            list-style: none;
            align-items: center;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--azul-marino);
            font-weight: 500;
            font-size: 0.8rem;
            position: relative;
            transition: color 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--dorado);
            transition: width 0.3s ease;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .nav-links a:hover {
            color: var(--dorado);
        }

        .btn-primary {
            background: var(--azul-marino);
            color: var(--blanco);
            padding: 0.9rem 2rem;
            border: none;
            border-radius: 0;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            display: inline-block;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-size: 0.8rem;
            border: 2px solid var(--azul-marino);
        }

        .btn-primary:hover {
            background: transparent;
            color: var(--azul-marino);
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(15, 42, 71, 0.2);
        }

        .btn-secondary {
            background: transparent;
            color: var(--dorado);
            border: 2px solid var(--dorado);
            padding: 0.9rem 2rem;
            border-radius: 0;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            display: inline-block;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-size: 0.8rem;
        }

        .btn-secondary:hover {
            background: var(--dorado);
            color: var(--blanco);
            transform: translateY(-2px);
        }

        /* Hero Section */
        .hero {
            margin-top: 76px;
            min-height: 90vh;
            background: linear-gradient(135deg, var(--crema) 0%, var(--blanco) 50%, var(--crema) 100%);
            display: flex;
            align-items: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -20%;
            right: -10%;
            width: 600px;
            height: 600px;
            background: radial-gradient(circle, rgba(184, 148, 31, 0.08) 0%, transparent 70%);
            border-radius: 50%;
        }

        .hero::after {
            content: '';
            position: absolute;
            bottom: -10%;
            left: -5%;
            width: 400px;
            height: 400px;
            background: radial-gradient(circle, rgba(15, 42, 71, 0.05) 0%, transparent 70%);
            border-radius: 50%;
        }

        .hero-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 3rem 2rem;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
            position: relative;
            z-index: 1;
        }

        .hero-content h1 {
            font-size: 3.2rem;
            line-height: 1.2;
            margin-bottom: 1.5rem;
            color: var(--azul-marino);
            font-weight: 700;
        }

        .hero-content h1 span {
            color: var(--dorado);
            position: relative;
            display: inline-block;
        }

        .hero-content h1 span::after {
            content: '';
            position: absolute;
            bottom: 5px;
            left: 0;
            width: 100%;
            height: 8px;
            background: rgba(184, 148, 31, 0.2);
            z-index: -1;
        }

        .hero-content p {
            font-size: 1.15rem;
            color: var(--gris-texto);
            margin-bottom: 2.5rem;
            line-height: 1.8;
            font-weight: 400;
        }

        .hero-buttons {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .hero-visual {
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
        }

        .logo-hero-container {
            position: relative;
            width: 400px;
            height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .logo-hero-container img {
            width: 350px;
            height: 350px;
            object-fit: contain;
            filter: drop-shadow(0 20px 40px rgba(15, 42, 71, 0.15));
            animation: float 6s ease-in-out infinite;
            z-index: 2;
            position: relative;
        }

        .orbit-ring {
            position: absolute;
            border: 1px solid rgba(184, 148, 31, 0.3);
            border-radius: 50%;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
        }

        .orbit-ring:nth-child(1) {
            width: 380px;
            height: 380px;
            animation: rotate 30s linear infinite;
        }

        .orbit-ring:nth-child(2) {
            width: 420px;
            height: 420px;
            border-color: rgba(15, 42, 71, 0.1);
            animation: rotate 40s linear infinite reverse;
        }

        .orbit-dot {
            position: absolute;
            width: 8px;
            height: 8px;
            background: var(--dorado);
            border-radius: 50%;
            top: -4px;
            left: 50%;
            transform: translateX(-50%);
            box-shadow: 0 0 10px rgba(184, 148, 31, 0.5);
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-15px); }
        }

        @keyframes rotate {
            from { transform: translate(-50%, -50%) rotate(0deg); }
            to { transform: translate(-50%, -50%) rotate(360deg); }
        }

        /* About Section - Dra. Maria Mora */
        .about {
            padding: 6rem 2rem;
            background: var(--blanco);
            position: relative;
            overflow: hidden;
        }

        .about::before {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            width: 40%;
            height: 100%;
            background: linear-gradient(135deg, var(--crema) 0%, transparent 100%);
            opacity: 0.6;
        }

        .about-container {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1.2fr;
            gap: 4rem;
            align-items: center;
            position: relative;
            z-index: 1;
        }

        .about-image-container {
            position: relative;
        }

        .about-image-frame {
            position: relative;
            padding: 20px;
            background: var(--blanco);
            box-shadow: 0 20px 60px rgba(15, 42, 71, 0.15);
        }

        .about-image-frame::before {
            content: '';
            position: absolute;
            top: 10px;
            left: 10px;
            right: -10px;
            bottom: -10px;
            border: 2px solid var(--dorado);
            z-index: -1;
        }

        .about-image {
            width: 100%;
            height: 500px;
            object-fit: cover;
            filter: grayscale(20%);
            transition: all 0.4s ease;
        }

        .about-image-container:hover .about-image {
            filter: grayscale(0%);
        }

        .about-badge {
            position: absolute;
            bottom: -20px;
            right: -20px;
            background: var(--azul-marino);
            color: var(--blanco);
            padding: 1.5rem;
            text-align: center;
            min-width: 150px;
            box-shadow: 0 10px 30px rgba(15, 42, 71, 0.3);
        }

        .about-badge .years {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            color: var(--dorado);
            font-weight: 700;
            line-height: 1;
        }

        .about-badge .text {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-top: 0.5rem;
        }

        .about-content h2 {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
            color: var(--azul-marino);
        }

        .about-subtitle {
            color: var(--dorado);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 2px;
            font-size: 0.9rem;
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .about-subtitle::after {
            content: '';
            flex: 1;
            height: 1px;
            background: rgba(184, 148, 31, 0.3);
            max-width: 100px;
        }

        .about-content .lead {
            font-size: 1.2rem;
            color: var(--azul-marino);
            font-weight: 500;
            margin-bottom: 1.5rem;
            line-height: 1.6;
            font-family: 'Playfair Display', serif;
        }

        .about-content p {
            margin-bottom: 1.2rem;
            line-height: 1.8;
            color: var(--gris-texto);
        }

        .credentials {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.5rem;
            margin: 2rem 0;
        }

        .credential-item {
            display: flex;
            align-items: flex-start;
            gap: 1rem;
        }

        .credential-icon {
            width: 40px;
            height: 40px;
            background: rgba(184, 148, 31, 0.1);
            border: 1px solid var(--dorado);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--dorado);
            font-size: 1.2rem;
            flex-shrink: 0;
        }

        .credential-text h4 {
            font-size: 1rem;
            margin-bottom: 0.3rem;
            color: var(--azul-marino);
        }

        .credential-text p {
            font-size: 0.85rem;
            margin: 0;
            color: var(--gris-texto);
        }

        .signature {
            margin-top: 2rem;
            padding-top: 2rem;
            border-top: 1px solid rgba(184, 148, 31, 0.2);
        }

        .signature-name {
            font-family: 'Playfair Display', serif;
            font-size: 1.5rem;
            color: var(--azul-marino);
            font-style: italic;
        }

        .signature-title {
            color: var(--dorado);
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-top: 0.3rem;
        }

        /* Services Section */
        .services {
            padding: 6rem 2rem;
            background: var(--crema);
            position: relative;
        }

        .section-header {
            text-align: center;
            max-width: 800px;
            margin: 0 auto 4rem;
        }

        .section-header h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            position: relative;
            display: inline-block;
            padding-bottom: 1rem;
        }

        .section-header h2::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 3px;
            background: var(--dorado);
        }

        .section-header p {
            color: var(--gris-texto);
            font-size: 1.1rem;
            margin-top: 1.5rem;
            font-weight: 300;
        }

        .services-grid {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background: var(--blanco);
            padding: 2.5rem;
            transition: all 0.4s ease;
            border: 1px solid rgba(15, 42, 71, 0.08);
            position: relative;
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(15, 42, 71, 0.05);
        }

        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 4px;
            height: 100%;
            background: var(--dorado);
            transform: scaleY(0);
            transition: transform 0.4s ease;
        }

        .service-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(15, 42, 71, 0.1);
            border-color: rgba(184, 148, 31, 0.2);
        }

        .service-card:hover::before {
            transform: scaleY(1);
        }

        .service-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, rgba(184, 148, 31, 0.1) 0%, rgba(15, 42, 71, 0.05) 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 1.5rem;
            font-size: 1.8rem;
            color: var(--dorado);
            border: 1px solid rgba(184, 148, 31, 0.3);
            position: relative;
        }

        .service-icon::after {
            content: '';
            position: absolute;
            top: 5px;
            left: 5px;
            right: -5px;
            bottom: -5px;
            border: 1px solid rgba(15, 42, 71, 0.1);
            z-index: -1;
        }

        .service-card h3 {
            font-size: 1.3rem;
            margin-bottom: 1rem;
            color: var(--azul-marino);
            font-weight: 600;
        }

        .service-card p {
            font-size: 0.95rem;
            color: var(--gris-texto);
            line-height: 1.7;
            font-weight: 400;
        }

        .service-tag {
            display: inline-block;
            margin-top: 1.5rem;
            padding: 0.4rem 1.2rem;
            background: transparent;
            color: var(--dorado);
            border: 1px solid var(--dorado);
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            transition: all 0.3s ease;
        }

        .service-card:hover .service-tag {
            background: var(--dorado);
            color: var(--blanco);
        }

        /* Methodology Section */
        .methodology {
            padding: 6rem 2rem;
            background: var(--azul-marino);
            color: var(--blanco);
            position: relative;
            overflow: hidden;
        }

        .methodology::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
            opacity: 0.4;
        }

        .methodology .section-header h2 {
            color: var(--blanco);
        }

        .methodology .section-header h2::after {
            background: var(--dorado);
        }

        .methodology .section-header p {
            color: rgba(255, 255, 255, 0.8);
        }

        .methodology-grid {
            max-width: 1000px;
            margin: 4rem auto 0;
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 2rem;
            position: relative;
            z-index: 1;
        }

        .method-step {
            text-align: center;
            position: relative;
            padding: 2rem 1rem;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(184, 148, 31, 0.2);
            transition: all 0.3s ease;
        }

        .method-step:hover {
            background: rgba(255, 255, 255, 0.1);
            border-color: var(--dorado);
            transform: translateY(-5px);
        }

        .method-step:not(:last-child)::after {
            content: '→';
            position: absolute;
            top: 50%;
            right: -1.5rem;
            color: var(--dorado);
            font-size: 1.5rem;
            transform: translateY(-50%);
            opacity: 0.6;
        }

        .step-number {
            width: 60px;
            height: 60px;
            background: transparent;
            border: 2px solid var(--dorado);
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1.5rem;
            font-family: 'Playfair Display', serif;
            font-size: 1.5rem;
            color: var(--dorado);
            font-weight: 700;
            transition: all 0.3s ease;
        }

        .method-step:hover .step-number {
            background: var(--dorado);
            color: var(--azul-marino);
        }

        .method-step h3 {
            color: var(--blanco);
            font-size: 1.2rem;
            margin-bottom: 0.8rem;
            font-weight: 600;
        }

        .method-step p {
            font-size: 0.9rem;
            opacity: 0.85;
            line-height: 1.6;
            color: rgba(255, 255, 255, 0.9);
        }

        /* Stats Section */
        .stats {
            padding: 4rem 2rem;
            background: var(--dorado);
            position: relative;
            overflow: hidden;
        }

        .stats::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -10%;
            width: 400px;
            height: 400px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
        }

        .stats-grid {
            max-width: 1000px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 2rem;
            text-align: center;
            position: relative;
            z-index: 1;
        }

        .stat-item h4 {
            font-size: 3rem;
            color: var(--blanco);
            margin-bottom: 0.5rem;
            font-family: 'Playfair Display', serif;
            font-weight: 700;
        }

        .stat-item p {
            color: var(--azul-marino);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 2px;
            font-size: 0.85rem;
        }

        /* Resources Section */
        .resources {
            padding: 6rem 2rem;
            background: var(--blanco);
        }

        .articles-grid {
            max-width: 1200px;
            margin: 3rem auto 0;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }

        .article-card {
            background: var(--blanco);
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(15, 42, 71, 0.08);
            transition: all 0.4s ease;
            border: 1px solid rgba(15, 42, 71, 0.05);
        }

        .article-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 50px rgba(15, 42, 71, 0.12);
        }

        .article-image {
            height: 220px;
            background: linear-gradient(135deg, var(--azul-marino) 0%, var(--azul-logo) 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--dorado);
            font-size: 3.5rem;
            position: relative;
            overflow: hidden;
        }

        .article-image::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at top right, rgba(184, 148, 31, 0.2) 0%, transparent 60%);
        }

        .article-content {
            padding: 2rem;
        }

        .article-category {
            color: var(--dorado);
            font-size: 0.75rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 0.8rem;
            display: inline-block;
            border-bottom: 2px solid var(--dorado);
            padding-bottom: 0.3rem;
        }

        .article-card h3 {
            font-size: 1.3rem;
            margin-bottom: 1rem;
            line-height: 1.4;
            color: var(--azul-marino);
            font-weight: 600;
        }

        .article-card p {
            font-size: 0.95rem;
            color: var(--gris-texto);
            line-height: 1.7;
            margin-bottom: 1.5rem;
        }

        .read-more {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            color: var(--azul-marino);
            text-decoration: none;
            font-weight: 600;
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: all 0.3s ease;
            border-bottom: 2px solid transparent;
            padding-bottom: 0.2rem;
        }

        .read-more:hover {
            color: var(--dorado);
            border-bottom-color: var(--dorado);
            gap: 0.8rem;
        }

        /* Contact Section */
        .contact {
            padding: 6rem 2rem;
            background: var(--crema);
            position: relative;
        }

        .contact::before {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            width: 40%;
            height: 100%;
            background: linear-gradient(135deg, rgba(184, 148, 31, 0.05) 0%, transparent 100%);
        }

        .contact-container {
            max-width: 1000px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: start;
            position: relative;
            z-index: 1;
        }

        .contact-info h3 {
            font-size: 2.2rem;
            margin-bottom: 1.5rem;
            color: var(--azul-marino);
        }

        .contact-info > p {
            margin-bottom: 2.5rem;
            line-height: 1.8;
            color: var(--gris-texto);
            font-size: 1.05rem;
        }

        .contact-detail {
            display: flex;
            align-items: flex-start;
            gap: 1.2rem;
            margin-bottom: 2rem;
            padding: 1.5rem;
            background: var(--blanco);
            border-left: 3px solid var(--dorado);
            transition: all 0.3s ease;
            box-shadow: 0 5px 20px rgba(15, 42, 71, 0.05);
        }

        .contact-detail:hover {
            transform: translateX(5px);
            box-shadow: 0 5px 20px rgba(15, 42, 71, 0.1);
        }

        .contact-icon {
            width: 50px;
            height: 50px;
            background: var(--crema);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--dorado);
            font-size: 1.3rem;
            flex-shrink: 0;
            border: 1px solid rgba(184, 148, 31, 0.3);
        }

        .contact-detail div strong {
            color: var(--azul-marino);
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            display: block;
            margin-bottom: 0.3rem;
        }

        .contact-detail div {
            color: var(--gris-texto);
            font-size: 0.95rem;
        }

        .contact-form {
            background: var(--blanco);
            padding: 3rem;
            box-shadow: 0 10px 40px rgba(15, 42, 71, 0.1);
            border: 1px solid rgba(15, 42, 71, 0.05);
            position: relative;
        }

        .contact-form::before {
            content: '';
            position: absolute;
            top: 10px;
            left: 10px;
            right: -10px;
            bottom: -10px;
            border: 1px solid rgba(184, 148, 31, 0.2);
            z-index: -1;
        }

        .form-group {
            margin-bottom: 1.8rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.6rem;
            color: var(--azul-marino);
            font-weight: 600;
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 1rem;
            border: 1px solid rgba(15, 42, 71, 0.15);
            border-radius: 0;
            font-family: 'Montserrat', sans-serif;
            font-size: 0.95rem;
            transition: all 0.3s ease;
            background: var(--gris-claro);
        }

        .form-group input:focus,
        .form-group textarea:focus,
        .form-group select:focus {
            outline: none;
            border-color: var(--dorado);
            background: var(--blanco);
            box-shadow: 0 0 0 3px rgba(184, 148, 31, 0.1);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 120px;
        }

        .btn-submit {
            width: 100%;
            background: var(--azul-marino);
            color: var(--blanco);
            padding: 1.2rem;
            border: none;
            font-weight: 600;
            font-size: 0.9rem;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 2px;
            border: 2px solid var(--azul-marino);
        }

        .btn-submit:hover {
            background: transparent;
            color: var(--azul-marino);
            transform: translateY(-2px);
        }

        /* Footer */
        footer {
            background: var(--azul-marino);
            color: var(--blanco);
            padding: 4rem 2rem 2rem;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        footer::before {
            content: '';
            position: absolute;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 200px;
            height: 3px;
            background: var(--dorado);
        }

        .footer-content {
            max-width: 800px;
            margin: 0 auto;
            position: relative;
            z-index: 1;
        }

        .footer-logo-img {
            width: 100px;
            height: 100px;
            margin: 0 auto 1.5rem;
            filter: brightness(0) invert(1) drop-shadow(0 0 10px rgba(184, 148, 31, 0.3));
        }

        .footer-tagline {
            color: rgba(255, 255, 255, 0.8);
            margin-bottom: 2.5rem;
            font-style: italic;
            font-size: 1.1rem;
            font-family: 'Playfair Display', serif;
        }

        .footer-links {
            display: flex;
            justify-content: center;
            gap: 2.5rem;
            margin-bottom: 3rem;
            flex-wrap: wrap;
        }

        .footer-links a {
            color: rgba(255, 255, 255, 0.7);
            text-decoration: none;
            transition: color 0.3s ease;
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            position: relative;
        }

        .footer-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 1px;
            background: var(--dorado);
            transition: width 0.3s ease;
        }

        .footer-links a:hover {
            color: var(--dorado);
        }

        .footer-links a:hover::after {
            width: 100%;
        }

        .footer-bottom {
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            padding-top: 2rem;
            color: rgba(255, 255, 255, 0.5);
            font-size: 0.85rem;
        }

        /* Mobile Menu */
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            font-size: 1.5rem;
            color: var(--azul-marino);
            cursor: pointer;
        }

        /* Responsive */
        @media (max-width: 968px) {
            .hero-container {
                grid-template-columns: 1fr;
                text-align: center;
                gap: 3rem;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .logo-hero-container {
                width: 300px;
                height: 300px;
            }

            .logo-hero-container img {
                width: 250px;
                height: 250px;
            }

            .orbit-ring:nth-child(1) {
                width: 280px;
                height: 280px;
            }

            .orbit-ring:nth-child(2) {
                width: 320px;
                height: 320px;
            }

            .about-container {
                grid-template-columns: 1fr;
                gap: 3rem;
            }

            .about-image {
                height: 400px;
            }

            .methodology-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            .method-step:nth-child(2)::after {
                display: none;
            }

            .stats-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            .contact-container {
                grid-template-columns: 1fr;
            }

            .nav-links {
                display: none;
            }

            .mobile-menu-btn {
                display: block;
            }

            .credentials {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 600px) {
            .hero-content h1 {
                font-size: 2rem;
            }

            .methodology-grid {
                grid-template-columns: 1fr;
            }

            .method-step::after {
                display: none !important;
            }

            .stats-grid {
                grid-template-columns: 1fr;
                gap: 2.5rem;
            }

            .articles-grid {
                grid-template-columns: 1fr;
            }

            .services-grid {
                grid-template-columns: 1fr;
            }

            .hero-buttons {
                flex-direction: column;
                width: 100%;
            }

            .btn-primary, .btn-secondary {
                width: 100%;
                text-align: center;
            }

            .about-badge {
                right: 10px;
                bottom: -10px;
                padding: 1rem;
                min-width: 120px;
            }

            .about-badge .years {
                font-size: 2rem;
            }
        }

        /* Scroll animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Decorative elements */
        .gold-accent {
            color: var(--dorado);
        }

        .divider {
            width: 60px;
            height: 2px;
            background: var(--dorado);
            margin: 2rem auto;
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header id="header">
        <nav>
            <div class="logo-container">
                <img src="/mnt/kimi/upload/1001464098.jpg" alt="RDV Consultoría Metodológica" class="logo-img">
                <div class="logo-text-container">
                    <div class="logo-text">RDV</div>
                    <div class="logo-sub">Consultoría Metodológica</div>
                </div>
            </div>
            
            <ul class="nav-links">
                <li><a href="#inicio">Inicio</a></li>
                <li><a href="#nosotros">Nosotros</a></li>
                <li><a href="#servicios">Servicios</a></li>
                <li><a href="#metodologia">Metodología</a></li>
                <li><a href="#recursos">Recursos</a></li>
                <li><a href="#contacto" class="btn-primary">Agenda tu Asesoría</a></li>
            </ul>
            
            <button class="mobile-menu-btn">☰</button>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="inicio">
        <div class="hero-container">
            <div class="hero-content">
                <h1>La excelencia metodológica que tu <span>investigación</span> merece</h1>
                <p>Acompañamiento experto en tesis, artículos científicos y monografías con el rigor de la academia y la eficiencia de la inteligencia artificial.</p>
                <div class="hero-buttons">
                    <a href="#contacto" class="btn-primary">Comienza tu proyecto</a>
                    <a href="#nosotros" class="btn-secondary">Conoce a nuestra directora</a>
                </div>
            </div>
            
            <div class="hero-visual">
                <div class="logo-hero-container">
                    <div class="orbit-ring">
                        <div class="orbit-dot"></div>
                    </div>
                    <div class="orbit-ring"></div>
                    <img src="/mnt/kimi/upload/1001464098.jpg" alt="RDV Consultoría Metodológica Logo">
                </div>
            </div>
        </div>
    </section>

    <!-- About Section - Dra. Maria Mora -->
    <section class="about" id="nosotros">
        <div class="about-container">
            <div class="about-image-container fade-in">
                <div class="about-image-frame">
                    <img src="/mnt/kimi/upload/1001464101.png" alt="Dra. María Mora - Presidenta RDV Consultoría Metodológica" class="about-image">
                </div>
                <div class="about-badge">
                    <div class="years">15+</div>
                    <div class="text">Años de<br>Experiencia</div>
                </div>
            </div>
            
            <div class="about-content fade-in">
                <div class="about-subtitle">Nuestra Directora</div>
                <h2>Dra. María Mora</h2>
                <p class="lead">"Transformar el proceso investigativo en una experiencia de crecimiento académico y personal es nuestra misión."</p>
                
                <p>Doctora en Ciencias de la Educación con especialización en metodología de la investigación, la Dra. María Mora es la fundadora y presidenta de RDV Consultoría Metodológica y Presidenta de la Fundación Red de Vida.</p>
                
                <p>Su trayectoria de más de 15 años en el ámbito académico la ha convertido en una referente en el acompañamiento de procesos investigativos, habiendo dirigido y asesorado más de 500 proyectos de investigación exitosos en diversas áreas del conocimiento.</p>
                
                <div class="credentials">
                    <div class="credential-item">
                        <div class="credential-icon">🎓</div>
                        <div class="credential-text">
                            <h4>Doctorado</h4>
                            <p>Ciencias de la Educación</p>
                        </div>
                    </div>
                    <div class="credential-item">
                        <div class="credential-icon">📚</div>
                        <div class="credential-text">
                            <h4>Especialista</h4>
                            <p>Metodología de Investigación</p>
                        </div>
                    </div>
                    <div class="credential-item">
                        <div class="credential-icon">🏆</div>
                        <div class="credential-text">
                            <h4>Presidenta</h4>
                            <p>Fundación Red de Vida</p>
                        </div>
                    </div>
                    <div class="credential-item">
                        <div class="credential-icon">🤖</div>
                        <div class="credential-text">
                            <h4>Diplomado</h4>
                            <p>Inteligencia Artificial</p>
                        </div>
                    </div>
                </div>
                
                <p>Su enfoque integra el rigor académico tradicional con las herramientas más avanzadas de inteligencia artificial, garantizando procesos de investigación eficientes, éticos y de alto impacto científico.</p>
                
                <div class="signature">
                    <div class="signature-name">Dra. María Mora</div>
                    <div class="signature-title">Presidenta & Fundadora</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="servicios">
        <div class="section-header fade-in">
            <h2>Servicios Especializados</h2>
            <p>Ofrecemos soluciones integrales para cada etapa de tu proceso investigativo, desde la concepción de la idea hasta la publicación final.</p>
        </div>
        
        <div class="services-grid">
            <div class="service-card fade-in">
                <div class="service-icon">📚</div>
                <h3>Tesis de Pregrado y Posgrado</h3>
                <p>Acompañamiento completo en la construcción de tu tesis. Desde el planteamiento del problema hasta la defensa final, garantizando rigor metodológico y normativa académica.</p>
                <span class="service-tag">Acompañamiento Total</span>
            </div>
            
            <div class="service-card fade-in">
                <div class="service-icon">📝</div>
                <h3>Artículos Científicos</h3>
                <p>Redacción, revisión y asesoría para publicación en revistas indexadas (Scopus, WoS). Optimización de estructura, argumentación y cumplimiento de guías de autor.</p>
                <span class="service-tag">Publicación Indexada</span>
            </div>
            
            <div class="service-card fade-in">
                <div class="service-icon">📖</div>
                <h3>Monografías y Trabajos Especiales</h3>
                <p>Desarrollo de monografías con estructura académica sólida. Especial atención en la coherencia argumentativa y el sustento bibliográfico riguroso.</p>
                <span class="service-tag">Especialización</span>
            </div>
            
            <div class="service-card fade-in">
                <div class="service-icon">✍️</div>
                <h3>Corrección de Estilo y Normativa</h3>
                <p>Revisión exhaustiva según normas APA, Vancouver u otras. Corrección de citas, referencias, formato y coherencia textual con herramientas de detección de similitud.</p>
                <span class="service-tag">Precisión Total</span>
            </div>
            
            <div class="service-card fade-in">
                <div class="service-icon">🤖</div>
                <h3>Asesoría con IA</h3>
                <p>Aprovechamos herramientas de inteligencia artificial para optimizar búsquedas bibliográficas, análisis de datos y detección de similitud, manteniendo siempre el rigor académico.</p>
                <span class="service-tag">Innovación</span>
            </div>
            
            <div class="service-card fade-in">
                <div class="service-icon">🎯</div>
                <h3>Redacción de Estilo</h3>
                <p>Mejora de la claridad, cohesión y coherencia de tus textos académicos. Adaptación al registro formal sin perder la naturalidad comunicativa.</p>
                <span class="service-tag">Calidad Textual</span>
            </div>
        </div>
    </section>

    <!-- Methodology Section -->
    <section class="methodology" id="metodologia">
        <div class="section-header fade-in">
            <h2>El Método RDV</h2>
            <p>Un proceso estructurado en cuatro fases diseñado para garantizar el éxito de tu investigación con acompañamiento personalizado.</p>
        </div>
        
        <div class="methodology-grid">
            <div class="method-step fade-in">
                <div class="step-number">01</div>
                <h3>Diagnóstico</h3>
                <p>Evaluamos tu tema, avance actual y necesidades específicas para diseñar un plan de trabajo personalizado.</p>
            </div>
            
            <div class="method-step fade-in">
                <div class="step-number">02</div>
                <h3>Estructura</h3>
                <p>Construimos el marco teórico-metodológico sólido: problema, objetivos, hipótesis y diseño de investigación.</p>
            </div>
            
            <div class="method-step fade-in">
                <div class="step-number">03</div>
                <h3>Desarrollo</h3>
                <p>Acompañamiento en la recolección, análisis de datos y redacción de resultados con revisión continua.</p>
            </div>
            
            <div class="method-step fade-in">
                <div class="step-number">04</div>
                <h3>Defensa</h3>
                <p>Preparación para la sustentación, correcciones finales y aseguramiento de la originalidad del trabajo.</p>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="stats">
        <div class="stats-grid fade-in">
            <div class="stat-item">
                <h4>500+</h4>
                <p>Proyectos Exitosos</p>
            </div>
            <div class="stat-item">
                <h4>98%</h4>
                <p>Tasa de Aprobación</p>
            </div>
            <div class="stat-item">
                <h4>50+</h4>
                <p>Publicaciones Indexadas</p>
            </div>
            <div class="stat-item">
                <h4>10+</h4>
                <p>Años de Experiencia</p>
            </div>
        </div>
    </section>

    <!-- Resources Section -->
    <section class="resources" id="recursos">
        <div class="section-header fade-in">
            <h2>Recursos y Artículos</h2>
            <p>Compartimos conocimiento académico riguroso para fortalecer la comunidad investigadora.</p>
        </div>
        
        <div class="articles-grid">
            <article class="article-card fade-in">
                <div class="article-image">📊</div>
                <div class="article-content">
                    <div class="article-category">Metodología</div>
                    <h3>5 Errores Comunes en el Planteamiento del Problema</h3>
                    <p>Aprende a evitar las trampas más frecuentes al definir tu problema de investigación y cómo estructurarlo correctamente desde el inicio.</p>
                    <a href="#" class="read-more">Leer más →</a>
                </div>
            </article>
            
            <article class="article-card fade-in">
                <div class="article-image">📑</div>
                <div class="article-content">
                    <div class="article-category">Normativa</div>
                    <h3>Guía Completa: Normas APA 7ma Edición</h3>
                    <p>Actualización completa con ejemplos prácticos de citas textuales, referencias bibliográficas y formato de documentos académicos.</p>
                    <a href="#" class="read-more">Leer más →</a>
                </div>
            </article>
            
            <article class="article-card fade-in">
                <div class="article-image">🔬</div>
                <div class="article-content">
                    <div class="article-category">Publicación</div>
                    <h3>Cómo Elegir la Revista Científica Adecuada</h3>
                    <p>Estrategias para identificar revistas indexadas de calidad, evaluar sus métricas y aumentar las probabilidades de aceptación de tu artículo.</p>
                    <a href="#" class="read-more">Leer más →</a>
                </div>
            </article>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contacto">
        <div class="contact-container">
            <div class="contact-info fade-in">
                <h3>Comienza tu proyecto hoy</h3>
                <p>La Dra. María Mora y su equipo están listos para acompañarte en tu proceso investigativo. Contáctanos para una evaluación inicial gratuita de tu proyecto.</p>
                
                <div class="contact-detail">
                    <div class="contact-icon">📧</div>
                    <div>
                        <strong>Email</strong>
                        contacto@rdvconsultoria.edu
                    </div>
                </div>
                
                <div class="contact-detail">
                    <div class="contact-icon">📱</div>
                    <div>
                        <strong>Teléfono</strong>
                        +XX XXX XXX XXXX
                    </div>
                </div>
                
                <div class="contact-detail">
                    <div class="contact-icon">🕐</div>
                    <div>
                        <strong>Horario</strong>
                        Lunes a Viernes: 9:00 - 18:00
                    </div>
                </div>

                <div class="contact-detail">
                    <div class="contact-icon">👩‍💼</div>
                    <div>
                        <strong>Directora</strong>
                        Dra. María Mora
                    </div>
                </div>
            </div>
            
            <form class="contact-form fade-in" onsubmit="handleSubmit(event)">
                <div class="form-group">
                    <label for="nombre">Nombre completo</label>
                    <input type="text" id="nombre" name="nombre" required placeholder="Tu nombre">
                </div>
                
                <div class="form-group">
                    <label for="email">Correo electrónico</label>
                    <input type="email" id="email" name="email" required placeholder="tu@email.com">
                </div>
                
                <div class="form-group">
                    <label for="servicio">Servicio de interés</label>
                    <select id="servicio" name="servicio" required>
                        <option value="">Selecciona un servicio</option>
                        <option value="tesis">Tesis de Pregrado/Posgrado</option>
                        <option value="articulo">Artículos Científicos</option>
                        <option value="monografia">Monografías</option>
                        <option value="correccion">Corrección de Estilo</option>
                        <option value="otro">Otro</option>
                    </select>
                </div>
                
                <div class="form-group">
                    <label for="mensaje">Cuéntanos sobre tu proyecto</label>
                    <textarea id="mensaje" name="mensaje" required placeholder="Describe tu tema, avance actual y qué tipo de apoyo necesitas..."></textarea>
                </div>
                
                <button type="submit" class="btn-submit">Solicitar Asesoría</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <img src="/mnt/kimi/upload/1001464098.jpg" alt="RDV" class="footer-logo-img">
            <div class="footer-tagline">"Ciencia, Rigor y Estrategia: Transformamos tu investigación en un éxito académico"</div>
            <div style="color: var(--dorado); margin-bottom: 1rem; font-size: 0.9rem;">Dra. María Mora - Presidenta & Fundadora</div>
            
            <div class="footer-links">
                <a href="#inicio">Inicio</a>
                <a href="#nosotros">Nosotros</a>
                <a href="#servicios">Servicios</a>
                <a href="#metodologia">Metodología</a>
                <a href="#recursos">Recursos</a>
                <a href="#contacto">Contacto</a>
            </div>
            
            <div class="footer-bottom">
                <p>&copy; 2026 RDV Consultoría Metodológica. Todos los derechos reservados.</p>
            </div>
        </div>
    </footer>

    <script>
        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Header scroll effect
        window.addEventListener('scroll', () => {
            const header = document.getElementById('header');
            if (window.scrollY > 100) {
                header.style.boxShadow = '0 2px 30px rgba(15, 42, 71, 0.15)';
            } else {
                header.style.boxShadow = '0 2px 20px rgba(15, 42, 71, 0.08)';
            }
        });

        // Intersection Observer for fade-in animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));

        // Form submission
        function handleSubmit(e) {
            e.preventDefault();
            
            const formData = new FormData(e.target);
            const data = Object.fromEntries(formData);
            
            console.log('Form submitted:', data);
            
            alert('¡Gracias por contactarnos! La Dra. María Mora y su equipo revisarán tu solicitud y se pondrán en contacto contigo en menos de 24 horas.');
            
            e.target.reset();
        }

        // Mobile menu toggle
        document.querySelector('.mobile-menu-btn').addEventListener('click', () => {
            const nav = document.querySelector('.nav-links');
            if (nav.style.display === 'flex') {
                nav.style.display = 'none';
            } else {
                nav.style.display = 'flex';
                nav.style.position = 'absolute';
                nav.style.top = '100%';
                nav.style.left = '0';
                nav.style.right = '0';
                nav.style.flexDirection = 'column';
                nav.style.background = 'white';
                nav.style.padding = '2rem';
                nav.style.boxShadow = '0 10px 30px rgba(0,0,0,0.1)';
                nav.style.gap = '1.5rem';
                nav.style.zIndex = '1000';
            }
        });
    </script>

</body>
</html>
