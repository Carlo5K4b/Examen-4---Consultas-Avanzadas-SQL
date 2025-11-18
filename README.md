/*  Carlos Alberto Beltrán  */
/*  Examen 4 - Consultas Avanzadas SQL  */
/* ------------------------------------------*/

USE Monedas

select * from Pais
select * from Moneda
select * from CambioMoneda


/*  Cantidad de paises que usan cada moneda  */
/* ------------------------------------------*/
SELECT 
    M.Id,
    M.Moneda,
    COUNT(P.Id) AS TotalPaises
FROM Moneda M
LEFT JOIN Pais P ON P.IdMoneda = M.Id
GROUP BY M.Id, M.Moneda
ORDER BY TotalPaises DESC;



/*  fecha del ultimo cambio registrado  */
/* ------------------------------------------*/

WITH UltimoCambio AS (
    SELECT 
        IdMoneda,
        Cambio,
        Fecha,
        ROW_NUMBER() OVER (PARTITION BY IdMoneda ORDER BY Fecha DESC) AS rn
    FROM CambioMoneda
),
ConteoPaises AS (
    SELECT 
        IdMoneda,
        COUNT(*) AS TotalPaises
    FROM Pais
    GROUP BY IdMoneda
)
SELECT 
    M.Id,
    M.Moneda,
    M.Sigla,
    U.Cambio AS UltimoCambio,
    U.Fecha AS FechaUltimoCambio,
    CP.TotalPaises
FROM Moneda M
LEFT JOIN UltimoCambio U 
       ON U.IdMoneda = M.Id 
      AND U.rn = 1
LEFT JOIN ConteoPaises CP
       ON CP.IdMoneda = M.Id
WHERE ISNULL(CP.TotalPaises, 0) > 0
ORDER BY CP.TotalPaises ASC, M.Moneda;



/*  El valor del ultimo cambio  */
/* ------------------------------------------*/


WITH UltimosCambios AS (
    SELECT 
        M.Moneda,
        CM.Cambio,
        CM.Fecha,
        ROW_NUMBER() OVER (PARTITION BY M.Id ORDER BY CM.Fecha DESC) AS RN
    FROM Moneda M
    JOIN CambioMoneda cm ON M.Id = CM.IdMoneda
)
SELECT 
    Moneda,
    Cambio AS UltimoCambio,
    Fecha AS UltimoFecha
FROM UltimosCambios
WHERE RN = 1
ORDER BY Moneda;


/*  El promedio de cambio de cambio en los ultimos 30 dias  */
/* ------------------------------------------*/


SELECT 
    M.Moneda,
    AVG(CM.Cambio) AS Promedio30Dias,
    MIN(CM.Fecha) AS PrimerCambioPeriodo,
    MAX(CM.Fecha) AS UltimoCambioPeriodo
FROM Moneda M
JOIN CambioMoneda CM ON CM.IdMoneda = M.Id
WHERE CM.Fecha >= DATEADD(DAY, -30, GETDATE())
GROUP BY M.Moneda;


/*  Clasificación de volatilidad */
/* ------------------------------------------*/

/*Ranking por cantidad de países que usan la moneda. 
      Usando WITH y subconsultas*/

WITH ConteoPaises AS (
    SELECT 
        M.Id,
        M.Moneda,
        (SELECT COUNT(*) 
         FROM Pais P 
         WHERE P.IdMoneda = M.Id) AS TotalPaises
    FROM Moneda M
),
RankingV AS (
    SELECT
        Moneda,
        TotalPaises,
        RANK() OVER (ORDER BY TotalPaises DESC) AS Ranking,
        CASE 
            WHEN TotalPaises >= 10 THEN 'Estable'
            WHEN TotalPaises BETWEEN 5 AND 9 THEN 'Media'
            ELSE 'Alta'
        END AS Volatilidad
    FROM ConteoPaises
)
SELECT *
FROM RankingV
ORDER BY Ranking;


