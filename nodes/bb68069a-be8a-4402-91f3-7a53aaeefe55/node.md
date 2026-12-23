---
id: "bb68069a-be8a-4402-91f3-7a53aaeefe55"
name: "Original preloading (dlopen+dlclose all three RTLD_GLOBAL) → RefBase crash"
micro_summary: "Matched the pre-session code: dlopen libutils/libstagefright/libmedia with RTLD_GLOBAL, then dlclose each. RefBase crash because dlclose resets RefBase::gRefBaseStatics. Same crash as the original RefBase init-order issue."
status: "discarded"
see_also: []
scope: "Matched the pre-session code: dlopen libutils/libstagefright/libmedia with RTLD_GLOBAL, then dlclose each. RefBase crash because dlclose resets RefBase::gRefBaseStatics. Same crash as the original RefBase init-order issue."
discard_reason: "Original preloading (dlopen+dlclose all three RTLD_GLOBAL) caused RefBase crash — dlclose resets RefBase::gRefBaseStatics"
position: 2048
---
