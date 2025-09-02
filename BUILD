py_library(
  name = "torchmetrics",
  srcs = glob(["src/torchmetrics/**/*.py"]),
  imports = ["src"],
  deps = [
    "@pip//numpy",
    "@pip//packaging",
    "@pip//lightning_utilities",
  ],
  visibility = ["//visibility:public"],
)
