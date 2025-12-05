import streamlit as st
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.colors as mcolors
import seaborn as sns

# --- 页面设置 ---
st.set_page_config(page_title="学术堆叠柱状图生成器", layout="wide")

st.title("📊 学术级 pI 分布堆叠柱状图生成器")
st.markdown("上传 Excel 数据，即可生成 Nature/Science 风格的图表。")

# --- 侧边栏：设置区 ---
st.sidebar.header("1. 数据上传")
uploaded_file = st.sidebar.file_uploader("上传 Excel 或 CSV 文件", type=["xlsx", "xls", "csv"])

st.sidebar.header("2. 图表参数设置")

# 字体设置
font_family = st.sidebar.selectbox("字体类型", ["Arial", "Times New Roman", "Helvetica", "Calibri"], index=0)
font_size = st.sidebar.slider("全局字号", 8, 24, 12)

# 标题设置
chart_title = st.sidebar.text_input("图表标题", value="Protein pI Distribution")
title_color = st.sidebar.color_picker("标题颜色", "#000000")

# 颜色主题
color_theme = st.sidebar.selectbox(
    "配色方案 (色块颜色)", 
    ["Spectral", "coolwarm", "viridis", "plasma", "Blues", "Reds", "Set2", "Set3"]
)
reverse_colors = st.sidebar.checkbox("反转颜色顺序", value=True)

# 形状与布局
bar_width = st.sidebar.slider("柱子宽度 (Bar Width)", 0.1, 1.0, 0.8)
fig_width = st.sidebar.slider("图片宽度 (英寸)", 4, 15, 8)
fig_height = st.sidebar.slider("图片高度 (英寸)", 3, 10, 5)
legend_loc = st.sidebar.selectbox("图例位置", ["右侧外置", "上方", "底部"])

# --- 绘图逻辑 ---
if uploaded_file is not None:
    try:
        # 读取数据
        if uploaded_file.name.endswith('.csv'):
            df = pd.read_csv(uploaded_file)
        else:
            df = pd.read_excel(uploaded_file)
        
        st.sidebar.success("数据读取成功！")
        
        # 假设第一列是X轴标签（样品名），其余列是堆叠的数据
        x_col = df.columns[0]
        y_cols = df.columns[1:]
        
        # 确保数据归一化（变成100%堆叠图）
        # 计算每行的总和
        df['total'] = df[y_cols].sum(axis=1)
        # 将数值转换为比例 (0-1)
        df_percent = df.copy()
        for col in y_cols:
            df_percent[col] = df[col] / df['total']
        
        # 设置全局绘图风格
        plt.rcParams['font.family'] = font_family
        plt.rcParams['font.size'] = font_size
        
        # 创建画布
        fig, ax = plt.subplots(figsize=(fig_width, fig_height))
        
        # 获取颜色板
        palette = sns.color_palette(color_theme, n_colors=len(y_cols))
        if reverse_colors:
            palette = palette[::-1]
        
        # 绘制堆叠柱状图
        bottom_values = [0] * len(df)
        
        for idx, col in enumerate(y_cols):
            ax.bar(
                df_percent[x_col], 
                df_percent[col], 
                bottom=bottom_values, 
                label=col, 
                color=palette[idx],
                width=bar_width,
                edgecolor='black', # 给色块加黑边，更清晰
                linewidth=0.5      # 边框粗细
            )
            # 更新底部基准线
            bottom_values = [i+j for i,j in zip(bottom_values, df_percent[col])]

        # 设置标题和标签
        ax.set_title(chart_title, color=title_color, pad=20, fontweight='bold')
        ax.set_ylabel("Proportion")
        ax.set_xlabel("") # 通常这种图X轴不需要额外写"Sample"
        
        # 设置坐标轴样式 (更像学术图表)
        ax.spines['top'].set_visible(False)
        ax.spines['right'].set_visible(False)
        ax.tick_params(axis='x', rotation=45) # X轴标签旋转，防止重叠
        
        # 设置图例
        if legend_loc == "右侧外置":
            ax.legend(title="pI Range", bbox_to_anchor=(1.05, 1), loc='upper left', frameon=False)
        elif legend_loc == "上方":
            ax.legend(title="pI Range", bbox_to_anchor=(0., 1.02, 1., .102), loc='lower left', ncol=len(y_cols)//2, mode="expand", borderaxespad=0., frameon=False)
        else:
            ax.legend(title="pI Range", loc='best', frameon=False)

        plt.tight_layout()

        # --- 展示与下载 ---
        st.pyplot(fig)
        
        st.markdown("---")
        st.subheader("下载图表")
        
        # 保存为文件名
        fn = "stacked_barplot.png"
        plt.savefig(fn, dpi=300, bbox_inches='tight')
        
        with open(fn, "rb") as file:
            btn = st.download_button(
                label="📥 下载高分辨率图片 (PNG)",
                data=file,
                file_name=fn,
                mime="image/png"
            )
            
        fn_pdf = "stacked_barplot.pdf"
        plt.savefig(fn_pdf, format='pdf', bbox_inches='tight')
        with open(fn_pdf, "rb") as file:
             btn_pdf = st.download_button(
                label="📥 下载矢量图 (PDF - 投稿用)",
                data=file,
                file_name=fn_pdf,
                mime="application/pdf"
            )

    except Exception as e:
        st.error(f"发生错误：请检查你的 Excel 格式是否正确。\n错误信息: {e}")
        st.info("提示：Excel 第一列应为样品名称，随后的列为数值。")

else:
    st.info("👈 请在左侧侧边栏上传你的数据文件 (.xlsx 或 .csv)")
    
    # 生成示例数据供用户下载
    st.subheader("没有数据？下载模板试试：")
    sample_data = {
        'Sample': ['Control', 'LNP-A', 'LNP-B', 'LNP-C'],
        '<4': [0.05, 0.02, 0.03, 0.04],
        '4-5': [0.10, 0.08, 0.09, 0.07],
        '5-6': [0.20, 0.15, 0.18, 0.16],
        '6-7': [0.30, 0.40, 0.35, 0.38],
        '7-8': [0.20, 0.25, 0.22, 0.24],
        '8-9': [0.10, 0.08, 0.11, 0.09],
        '>9': [0.05, 0.02, 0.02, 0.02]
    }
    df_sample = pd.DataFrame(sample_data)
    st.dataframe(df_sample) 
