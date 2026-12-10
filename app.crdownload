"""NutriScope - ứng dụng Streamlit khám phá dữ liệu snack từ Open Food Facts.

Chạy:  streamlit run app.py
"""
import re
from pathlib import Path
from typing import Optional

import numpy as np
import pandas as pd
import plotly.express as px
import streamlit as st

DATA_PATH = Path(__file__).parent / "data" / "openfoodfacts_snacks_clean.csv"

NUTRIENTS = {
    "energy_kcal_100g": "Năng lượng (kcal)",
    "sugars_100g": "Đường (g)",
    "fat_100g": "Chất béo (g)",
    "saturated_fat_100g": "Béo bão hòa (g)",
    "salt_100g": "Muối (g)",
    "proteins_100g": "Protein (g)",
}
VALID_GRADES = ["a", "b", "c", "d", "e"]
GRADE_COLORS = {
    "a": "#038141", "b": "#85BB2F", "c": "#FECB02", "d": "#EE8100", "e": "#E63E11",
}

# Từ khóa thành phần đa ngôn ngữ (dữ liệu chủ yếu là tiếng Pháp/Anh).
KEYWORDS = {
    "đường (sugar)": r"sugar|sucre|zucker|az[uú]car|zucchero",
    "muối (salt)": r"salt|sel|salz|sal",
    "bột mì/bột (flour)": r"flour|farine|harina|mehl",
    "sữa (milk)": r"milk|lait|leche|latte|milch",
    "cacao (cocoa)": r"cocoa|cacao|kakao",
    "lúa mì (wheat)": r"wheat|bl[eé]|trigo|weizen",
    "ngô (corn)": r"corn|ma[iï]s|maize",
    "tinh bột (starch)": r"starch|amidon|almid[oó]n",
    "siro glucose": r"glucose syrup|sirop de glucose|glucose-fructose",
    "dầu cọ (palm oil)": r"palm|palme",
    "dầu thực vật": r"vegetable oils?|huiles? v[eé]g[eé]tales?|"
                    r"huiles? de (?:colza|tournesol)|sunflower oil|rapeseed oil",
}


@st.cache_data
def load_data(path: Path = DATA_PATH) -> pd.DataFrame:
    df = pd.read_csv(path)
    # Loại các cột không mang thông tin (toàn trống / chỉ 1 giá trị / dict dài).
    drop_cols = [
        "nutrition_data", "nutrition_data_prepared_per", "nutrition_data_prepared",
        "no_nutrition_data", "serving_quantity", "nutriments_estimated",
        "nutrition_data_per",
    ]
    df = df.drop(columns=[c for c in drop_cols if c in df.columns])
    df["nutriscore_grade"] = df["nutriscore_grade"].astype(str).str.lower()
    df["product_name"] = df["product_name"].fillna("(không tên)")
    df["brands"] = df["brands"].fillna("(không rõ)")
    return df


def filter_products(
    data: pd.DataFrame,
    grades: Optional[list] = None,
    min_sugar: Optional[float] = None,
    max_sugar: Optional[float] = None,
    max_salt: Optional[float] = None,
    min_protein: Optional[float] = None,
    keyword: str = "",
) -> pd.DataFrame:
    """Lọc sản phẩm theo ngưỡng dinh dưỡng; không sửa DataFrame gốc."""
    result = data.copy()
    if grades:
        result = result[result["nutriscore_grade"].isin(grades)]
    if min_sugar is not None:
        result = result[result["sugars_100g"] >= min_sugar]
    if max_sugar is not None:
        result = result[result["sugars_100g"] <= max_sugar]
    if max_salt is not None:
        result = result[result["salt_100g"] <= max_salt]
    if min_protein is not None:
        result = result[result["proteins_100g"] >= min_protein]
    if keyword.strip():
        mask = result["product_name"].str.contains(keyword.strip(), case=False, na=False) | \
               result["brands"].str.contains(keyword.strip(), case=False, na=False)
        result = result[mask]
    return result


def numpy_summary(series: pd.Series) -> dict:
    values = pd.to_numeric(series, errors="coerce").dropna().to_numpy(dtype=float)
    if values.size == 0:
        return {"n": 0}
    return {
        "n": int(values.size),
        "mean": float(np.mean(values)),
        "median": float(np.median(values)),
        "std": float(np.std(values, ddof=1)) if values.size > 1 else 0.0,
        "q1": float(np.percentile(values, 25)),
        "q3": float(np.percentile(values, 75)),
        "min": float(np.min(values)),
        "max": float(np.max(values)),
    }


def keyword_counts(texts: pd.Series) -> pd.DataFrame:
    rows = []
    for label, pattern in KEYWORDS.items():
        rx = re.compile(r"\b(?:" + pattern + r")\b", flags=re.IGNORECASE)
        n = int(texts.fillna("").apply(lambda t: bool(rx.search(t))).sum())
        rows.append((label, n))
    out = pd.DataFrame(rows, columns=["Thành phần", "Số sản phẩm"])
    return out.sort_values("Số sản phẩm", ascending=False).reset_index(drop=True)


def main() -> None:
    st.set_page_config(page_title="NutriScope", page_icon="🥨", layout="wide")
    st.title("🥨 NutriScope")
    st.caption(
        "Phân tích đặc điểm dinh dưỡng của thực phẩm đóng gói (nhóm snack) · "
        "Nguồn: Open Food Facts · Đồ án Python nâng cao"
    )

    df = load_data()

    # ---------- Sidebar: bộ lọc ----------
    st.sidebar.header("Bộ lọc")
    grades = st.sidebar.multiselect(
        "Nutri-Score", VALID_GRADES, default=VALID_GRADES,
        format_func=str.upper,
        help="Sản phẩm không có nhãn hợp lệ (unknown / not-applicable) bị ẩn khi lọc.",
    )
    sugar_range = st.sidebar.slider("Đường (g/100g)", 0.0, 60.0, (0.0, 60.0), step=1.0)
    max_salt = st.sidebar.slider("Muối tối đa (g/100g)", 0.0, 3.0, 3.0, step=0.1)
    min_protein = st.sidebar.slider("Protein tối thiểu (g/100g)", 0.0, 26.0, 0.0, step=0.5)
    keyword = st.sidebar.text_input("Tìm theo tên sản phẩm / thương hiệu")

    view = filter_products(
        df, grades=grades, min_sugar=sugar_range[0], max_sugar=sugar_range[1],
        max_salt=max_salt, min_protein=min_protein, keyword=keyword,
    )

    c1, c2, c3, c4 = st.columns(4)
    c1.metric("Sản phẩm (sau lọc)", len(view), delta=f"/{len(df)} tổng")
    c2.metric("Thương hiệu", view["brands"].nunique())
    c3.metric("Đường trung bình", f"{view['sugars_100g'].mean():.1f} g" if len(view) else "–")
    c4.metric("Năng lượng trung bình", f"{view['energy_kcal_100g'].mean():.0f} kcal" if len(view) else "–")

    if view.empty:
        st.warning("Không có sản phẩm nào thỏa bộ lọc hiện tại.")
        return

    tab1, tab2, tab3, tab4, tab5 = st.tabs(
        ["📊 Dinh dưỡng", "🔗 Tương quan", "🧂 Thành phần", "🏷️ Nutri-Score & NOVA", "🗂️ Dữ liệu"]
    )

    # ---------- Tab 1: phân phối ----------
    with tab1:
        col = st.selectbox("Chỉ tiêu", list(NUTRIENTS), format_func=NUTRIENTS.get)
        left, right = st.columns(2)
        fig = px.histogram(view, x=col, nbins=30, labels={col: NUTRIENTS[col]},
                           title=f"Phân phối {NUTRIENTS[col]}")
        left.plotly_chart(fig, width="stretch")
        box_df = view[view["nutriscore_grade"].isin(VALID_GRADES)]
        fig = px.box(box_df, x="nutriscore_grade", y=col,
                     category_orders={"nutriscore_grade": VALID_GRADES},
                     color="nutriscore_grade", color_discrete_map=GRADE_COLORS,
                     labels={col: NUTRIENTS[col], "nutriscore_grade": "Nutri-Score"},
                     title=f"{NUTRIENTS[col]} theo Nutri-Score")
        right.plotly_chart(fig, width="stretch")

        st.subheader("Thống kê mô tả (NumPy)")
        summary = pd.DataFrame({NUTRIENTS[c]: numpy_summary(view[c]) for c in NUTRIENTS}).T
        st.dataframe(summary.round(2), width="stretch")

    # ---------- Tab 2: tương quan ----------
    with tab2:
        corr = view[list(NUTRIENTS)].corr(numeric_only=True).rename(
            index=NUTRIENTS, columns=NUTRIENTS)
        fig = px.imshow(corr.round(2), text_auto=True, zmin=-1, zmax=1,
                        color_continuous_scale="RdBu_r",
                        title="Ma trận tương quan giữa các chỉ tiêu dinh dưỡng")
        st.plotly_chart(fig, width="stretch")
        x = st.selectbox("Trục X", list(NUTRIENTS), index=1, format_func=NUTRIENTS.get)
        y = st.selectbox("Trục Y", list(NUTRIENTS), index=0, format_func=NUTRIENTS.get)
        fig = px.scatter(view, x=x, y=y, color="nutriscore_grade",
                         color_discrete_map=GRADE_COLORS,
                         hover_data=["product_name", "brands"],
                         labels={x: NUTRIENTS[x], y: NUTRIENTS[y]})
        st.plotly_chart(fig, width="stretch")
        st.caption("Tương quan chỉ mô tả mức đồng biến/nghịch biến, không chứng minh quan hệ nhân quả.")

    # ---------- Tab 3: thành phần ----------
    with tab3:
        kc = keyword_counts(view["ingredients_clean"])
        fig = px.bar(kc, x="Số sản phẩm", y="Thành phần", orientation="h",
                     title="Số sản phẩm chứa từ khóa thành phần (đa ngôn ngữ)")
        fig.update_layout(yaxis={"categoryorder": "total ascending"})
        st.plotly_chart(fig, width="stretch")
        st.caption(
            "Danh sách thành phần chủ yếu bằng tiếng Pháp, nên mỗi từ khóa được so khớp "
            "cùng lúc với bản tiếng Anh và tiếng Pháp (ví dụ sugar|sucre)."
        )
        st.subheader("Số phụ gia theo NOVA")
        nova = view.dropna(subset=["nova_group"]).copy()
        nova["nova_group"] = nova["nova_group"].astype(int).astype(str)
        fig = px.box(nova, x="nova_group", y="additives_n",
                     labels={"nova_group": "Nhóm NOVA", "additives_n": "Số phụ gia"})
        st.plotly_chart(fig, width="stretch")

    # ---------- Tab 4: Nutri-Score & NOVA ----------
    with tab4:
        l, r = st.columns(2)
        g = (view["nutriscore_grade"].value_counts()
             .reindex(VALID_GRADES).fillna(0).astype(int).reset_index())
        g.columns = ["Nutri-Score", "Số sản phẩm"]
        g["Nutri-Score"] = g["Nutri-Score"].str.upper()
        fig = px.bar(g, x="Nutri-Score", y="Số sản phẩm", color="Nutri-Score",
                     color_discrete_map={k.upper(): v for k, v in GRADE_COLORS.items()},
                     title="Phân bố Nutri-Score")
        l.plotly_chart(fig, width="stretch")
        n = view["nova_group"].dropna().astype(int).value_counts().sort_index().reset_index()
        n.columns = ["Nhóm NOVA", "Số sản phẩm"]
        n["Nhóm NOVA"] = n["Nhóm NOVA"].astype(str)
        fig = px.bar(n, x="Nhóm NOVA", y="Số sản phẩm", title="Phân bố NOVA")
        r.plotly_chart(fig, width="stretch")
        st.subheader("Trung bình chỉ tiêu theo Nutri-Score")
        means = (view[view["nutriscore_grade"].isin(VALID_GRADES)]
                 .groupby("nutriscore_grade")[list(NUTRIENTS)].mean().round(1)
                 .rename(columns=NUTRIENTS))
        st.dataframe(means, width="stretch")

    # ---------- Tab 5: dữ liệu ----------
    with tab5:
        show = ["product_name", "brands", "nutriscore_grade", "nova_group",
                *NUTRIENTS, "additives_n"]
        st.dataframe(view[show], width="stretch", hide_index=True)
        st.download_button(
            "⬇️ Tải CSV đã lọc",
            view[show].to_csv(index=False).encode("utf-8-sig"),
            file_name="nutriscope_filtered.csv", mime="text/csv",
        )

    st.divider()
    st.caption(
        "Dữ liệu cộng đồng từ Open Food Facts (giấy phép ODbL); có thể thiếu hoặc không đồng nhất. "
        "Kết quả chỉ mô tả tập mẫu, không phải kết luận y khoa."
    )


if __name__ == "__main__":
    main()
