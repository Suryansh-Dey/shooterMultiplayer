CXX = g++
CXXFLAGS = -std=c++17 -O3
BIN_DIR = bin
SRC = src/main.cxx
SOURCES = $(wildcard src/*.cxx src/UI/*.cxx)

ifeq ($(OS),Windows_NT)
# Windows (MSYS2/MinGW) build using the bundled dependencies
TARGET = $(BIN_DIR)/Magic.exe
INCLUDE_PATH = -I dependencies/SDL2/include -I dependencies/curl/include
LIBRARY_PATH = -L dependencies/SDL2/lib -L dependencies/curl/lib
LDFLAGS = -lmingw32 -lSDL2main -lSDL2 -lSDL2_image -lcurl -lSDL2_ttf
else
# Linux build using system libraries via pkg-config
# Arch:   sudo pacman -S sdl2 sdl2_image sdl2_ttf curl pkgconf
# Debian: sudo apt install libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev libcurl4-openssl-dev pkg-config
PKGS = sdl2 SDL2_image SDL2_ttf libcurl
TARGET = $(BIN_DIR)/Magic
INCLUDE_PATH := $(shell pkg-config --cflags $(PKGS) 2>/dev/null)
LDFLAGS := $(shell pkg-config --libs $(PKGS) 2>/dev/null) -pthread
endif

.PHONY: all run clean check-deps

all: check-deps $(TARGET)

$(TARGET): $(SOURCES) | $(BIN_DIR)
	$(CXX) $(CXXFLAGS) -o $@ $(SRC) $(INCLUDE_PATH) $(LIBRARY_PATH) $(LDFLAGS)

$(BIN_DIR):
	mkdir -p $(BIN_DIR)

check-deps:
ifneq ($(OS),Windows_NT)
	@pkg-config --exists $(PKGS) || { echo "Missing libraries:"; \
		for p in $(PKGS); do pkg-config --exists $$p || echo "  $$p"; done; exit 1; }
endif

# Resources are loaded from ../resources, so run from inside bin/
run: all
	cd $(BIN_DIR) && ./$(notdir $(TARGET))

clean:
	rm -f $(BIN_DIR)/Magic
