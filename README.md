# HtmlRafael 
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Globo.com - Ajuste Final</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; background-color: #fff; }
        
        /* Centraliza o site na tela */
        .container { width: 100%; max-width: 800px; margin: 20px auto; border-collapse: collapse; }
        
        /* Ajuste da Imagem Principal */
        .imagem-principal { width: 100%; display: block; }
        
        /* Camada de texto sobre a imagem */
        .box-manchete { 
            position: relative; 
            margin-top: -120px; /* Sobe o texto para cima da foto */
            padding: 20px;
            background: linear-gradient(transparent, rgba(0,0,0,0.9));
            color: white;
            font-size: 32px;
            font-weight: bold;
        }

        /* Faixa Vermelha */
        .faixa-vermelha { background-color: #bc1006; color: white; padding: 15px; font-size: 14px; font-weight: bold; }
        .bullet { color: #f8a5a1; margin-right: 5px; }

        /* Notícias Inferiores */
        .col-noticia { width: 33.33%; padding: 20px 10px 0 0; vertical-align: top; }
        .foto-mini { width: 100%; border-radius: 8px; margin-bottom: 10px; }
        .link { color: #bc1006; font-size: 18px; font-weight: bold; text-decoration: none; display: block; }
        .apoio { color: #444; font-size: 13px; margin-top: 5px; display: block; }
    </style>
</head>
<body>

    <table class="container">
        <tr>
            <td colspan="3">
                <img src="globocom.png" class="imagem-principal" alt="Foto Principal">
                <div class="box-manchete">
                    Trump afirma que 'tudo foi destruído' no Irã e promete 3ª onda de ataques
                </div>
            </td>
        </tr>

        <tr>
            <td class="faixa-vermelha" width="33%">
                <span class="bullet">•</span> Israel ataca reunião que definiria o novo líder do Irã
            </td>
            <td class="faixa-vermelha" width="33%">
                <span class="bullet">•</span> Agência: estrondos são ouvidos em Dubai e Doha
            </td>
            <td class="faixa-vermelha" width="34%">
                <span class="bullet">•</span> General do Irã ameaça centros econômicos
            </td>
        </tr>

        <tr>
            <td class="col-noticia">
                <img src="globocom.png" class="foto-mini">
                <a class="link">Multidão no Irã vai a funeral de crianças; ONU pede apuração</a>
                <span class="apoio"><span style="color:#bc1006">•</span> Escalada nuclear pode ser fatal</span>
            </td>
            <td class="col-noticia">
                <img src="globocom.png" class="foto-mini">
                <a class="link">Trump ameaça usar bases da Espanha sem autorização</a>
                <span class="apoio"><span style="color:#bc1006">•</span> O que está por trás do conflito?</span>
            </td>
            <td class="col-noticia" style="padding-right: 0;">
                <img src="globocom.png" class="foto-mini">
                <a class="link">Valores da guerra: drones de US$ 20 mil x mísseis de US$ 4 mi</a>
                <span class="apoio"><span style="color:#bc1006">•</span> Emirados criam corredor para voos</span>
            </td>
        </tr>
    </table>

</body>
</html>
