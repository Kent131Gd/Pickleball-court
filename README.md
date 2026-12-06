import open3d as o3d

# Load tickleballs with textures and materials
model = o3d.io.read_triangle_model("tickleballs.glb")

# Open the viewer with balanced studio lighting
o3d.visualization.draw(
    model,
    bg_color=(0.1, 0.1, 0.1, 1.0),
    show_skybox=False,
    ibl_intensity=15000
)