SHELL := /bin/bash

# Toolchain (Fedora 45 UCRT MinGW)
CXX      := x86_64-w64-mingw32ucrt-g++
WINDRES  := x86_64-w64-mingw32ucrt-windres
WINE     ?= wine
WINEPATH ?= winepath

# Set path
EXP_ROOT     := $(abspath $(CURDIR)/../..)
PKG_CACHE    := $(EXP_ROOT)/pkg-restore/packages
WINRT_GEN    := $(EXP_ROOT)/winrt-gen
CASE_INC     ?= /tmp/ucrt-case
SYSROOT_INC  ?= /usr/x86_64-w64-mingw32ucrt/sys-root/mingw/include

CPPWINRT_EXE ?= $(firstword $(wildcard $(PKG_CACHE)/microsoft.windows.cppwinrt/*/bin/*/cppwinrt.exe $(PKG_CACHE)/microsoft.windows.cppwinrt/*/bin/cppwinrt.exe))
WINMD_FILES  := $(wildcard references/*.winmd) $(shell find "$(PKG_CACHE)" -iname '*.winmd' 2>/dev/null | sort -u)
RAW_SDK_INC_DIRS := $(shell find "$(PKG_CACHE)" -path "$(PKG_CACHE)/*" -maxdepth 6 -type d -name 'include' 2>/dev/null | sort -u)
SDK_INC_DIRS     := $(filter-out /usr/include /usr/include/% /usr/local/include /usr/local/include/%,$(RAW_SDK_INC_DIRS))

# Note: Version is 2.7.2 and is hardcoded here, override it if required
BOOTSTRAP_LIB ?= $(PKG_CACHE)/microsoft.windowsappsdk.foundation/2.7.2/lib/native/x64/Microsoft.WindowsAppRuntime.Bootstrap.lib
BOOTSTRAP_DLL ?= $(PKG_CACHE)/microsoft.windowsappsdk.foundation/2.7.2/runtimes/win-x64/native/Microsoft.WindowsAppRuntime.Bootstrap.dll

CXXFLAGS := -std=c++20 -mcx16 -g
INCLUDES := -I$(CASE_INC) -I$(SYSROOT_INC) -I$(WINRT_GEN) -Iinclude $(addprefix -I,$(SDK_INC_DIRS))
RCFLAGS  := -I$(CASE_INC) -I.

LIBS     := -lole32 -loleaut32 -lruntimeobject $(if $(BOOTSTRAP_LIB),$(BOOTSTRAP_LIB),)
LDFLAGS  := -mwindows

HEADERS  := Property.hpp
OBJS     := SimpleCommand.o MainWindowViewModel.o App.o MainWindowView.o main.o res.o

.PHONY: all objs winrt-headers check-case-inc clean

all: winui-mingw.exe

objs: $(OBJS)

check-case-inc:
	@mkdir -p "$(CASE_INC)"
	@ln -sfn "$(SYSROOT_INC)/windows.h" "$(CASE_INC)/Windows.h"

winrt-headers:
	@test -n "$(CPPWINRT_EXE)" || (echo "cppwinrt.exe not found under $(PKG_CACHE)" >&2; exit 1)
	@mkdir -p "$(WINRT_GEN)"
	@args=(); \
	for f in $(WINMD_FILES); do \
		args+=(-in "$$($(WINEPATH) -w "$$f")"); \
	done; \
	$(WINE) "$(CPPWINRT_EXE)" "$${args[@]}" -out "$$($(WINEPATH) -w "$(WINRT_GEN)")"

%.o: %.cpp %.h $(HEADERS) check-case-inc
	$(CXX) -c $(CXXFLAGS) $(INCLUDES) $< -o $@

main.o: main.cpp check-case-inc
	$(CXX) -c $(CXXFLAGS) $(INCLUDES) $< -o $@

res.o: app.rc app.manifest check-case-inc
	$(WINDRES) $(RCFLAGS) app.rc -o res.o

winui-mingw.exe: $(OBJS)
	@if [ -z "$(BOOTSTRAP_LIB)" ]; then \
		echo "BOOTSTRAP_LIB is empty; objects built. Pass BOOTSTRAP_LIB=... to link." >&2; \
		exit 1; \
	fi
	$(CXX) $^ $(LIBS) $(LDFLAGS) -o $@
	@if [ -n "$(BOOTSTRAP_DLL)" ] && [ -f "$(BOOTSTRAP_DLL)" ]; then \
		cp "$(BOOTSTRAP_DLL)" ./; \
	fi

clean:
	rm -rf *.exe *.dll *.winmd *.o *.res
