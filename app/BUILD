load("@rules_java//java:defs.bzl", "java_binary", "java_library", "java_test")
load("@contrib_rules_jvm//java:defs.bzl", "java_junit5_test")

java_library(
    name = "app_lib",
    srcs = glob(["src/main/java/**/*.java"]),
    visibility = ["//visibility:public"],
    deps = [
        "//utilities",
        "@maven//:org_apache_commons_commons_text",
    ],
)

java_binary(
    name = "app",
    main_class = "org.example.app.App",
    runtime_deps = [":app_lib"],
)

java_junit5_test(
    name = "MessageUtilsTest",
    srcs = glob(["src/test/java/**/*.java"]),
    test_class = "org.example.app.MessageUtilsTest",
    deps = [
        ":app_lib",
        "@maven//:org_junit_jupiter_junit_jupiter",
        "@maven//:org_junit_jupiter_junit_jupiter_api",
        "@maven//:org_junit_platform_junit_platform_launcher",
        "@maven//:org_junit_platform_junit_platform_reporting",
    ],
)
