# create table kf analisis

CREATE OR REPLACE TABLE `noted-tempo-476810-c5.kimia_farma.kf_analisis` AS
SELECT
  t.transaction_id,
  t.date,
  t.branch_id,
  kc.branch_name,
  kc.kota,
  kc.provinsi,
  kc.rating AS rating_cabang,
  t.customer_name,
  t.product_id,
  p.product_name,
  t.price AS actual_price,
  t.discount_percentage,
  CASE 
    WHEN t.price <= 50000 THEN 0.10
    WHEN t.price > 50000 AND t.price <= 100000 THEN 0.15
    WHEN t.price > 100000 AND t.price <= 300000 THEN 0.20
    WHEN t.price > 300000 AND t.price <= 500000 THEN 0.25
    WHEN t.price > 500000 THEN 0.30
  END AS persentase_gross_laba,
  (t.price - (t.price * t.discount_percentage / 100)) AS nett_sales,
  ((t.price - (t.price * t.discount_percentage / 100)) *
   CASE 
      WHEN t.price <= 50000 THEN 0.10
      WHEN t.price > 50000 AND t.price <= 100000 THEN 0.15
      WHEN t.price > 100000 AND t.price <= 300000 THEN 0.20
      WHEN t.price > 300000 AND t.price <= 500000 THEN 0.25
      WHEN t.price > 500000 THEN 0.30
   END) AS nett_profit,
  t.rating AS rating_transaksi
FROM `noted-tempo-476810-c5.kimia_farma.kf_final_transaction` AS t
LEFT JOIN `noted-tempo-476810-c5.kimia_farma.kf_kantor_cabang` AS kc
  ON t.branch_id = kc.branch_id
LEFT JOIN `noted-tempo-476810-c5.kimia_farma.kf_product` AS p
  ON t.product_id = p.product_id;

# preview table kf analisis

SELECT
  *
FROM
  `noted-tempo-476810-c5.kimia_farma.kf_analisis`;

# create table Top 5 Cabang dengan Rating Cabang Tertinggi namun Rating Transaksi Terendah

CREATE OR REPLACE TABLE `noted-tempo-476810-c5.kimia_farma.top5_rating_cabang_vs_transaksi` AS
WITH cabang_summary AS (
  SELECT
    branch_id,
    branch_name,
    provinsi,
    AVG(rating_cabang) AS avg_rating_cabang,
    AVG(rating_transaksi) AS avg_rating_transaksi,
    COUNT(transaction_id) AS total_transaksi,
    SUM(nett_sales) AS total_nett_sales,
    SUM(nett_profit) AS total_profit
  FROM `noted-tempo-476810-c5.kimia_farma.kf_analisis`
  GROUP BY branch_id, branch_name, provinsi
)

SELECT
  branch_id,
  branch_name,
  provinsi,
  avg_rating_cabang,
  avg_rating_transaksi,
  total_transaksi,
  total_nett_sales,
  total_profit,
  ROW_NUMBER() OVER (
    ORDER BY avg_rating_cabang DESC, avg_rating_transaksi ASC
  ) AS rank_combined
FROM cabang_summary
WHERE avg_rating_cabang IS NOT NULL
  AND avg_rating_transaksi IS NOT NULL
ORDER BY avg_rating_cabang DESC, avg_rating_transaksi ASC
LIMIT 5;

# preview Top 5 Cabang dengan Rating Cabang Tertinggi namun Rating Transaksi Terendah

SELECT
  *
FROM
  `noted-tempo-476810-c5.kimia_farma.top5_rating_cabang_vs_transaksi`;
