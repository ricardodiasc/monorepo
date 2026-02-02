load("@rules_java//java:defs.bzl", "java_library", "java_test")
load("@contrib_rules_jvm//java:defs.bzl", "java_junit5_test")

java_library(
    name = "list",
    srcs = glob(["src/main/java/**/*.java"]),
    visibility = ["//visibility:public"],
)

java_junit5_test(
    name = "LinkedListTest",
    srcs = glob(["src/test/java/**/*.java"]),
    test_class = "org.example.list.LinkedListTest",
    deps = [
        ":list",
        "@maven//:org_junit_jupiter_junit_jupiter",
        "@maven//:org_junit_jupiter_junit_jupiter_api",
        "@maven//:org_junit_platform_junit_platform_launcher",
        "@maven//:org_junit_platform_junit_platform_reporting",
    ],
)
