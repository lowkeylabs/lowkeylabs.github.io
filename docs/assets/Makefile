.PHONY: stop jpg-to-webp png-to-webp mp4-to-smaller all

stop:
	@echo "Conversion helpers:"
	@echo "  make jpg-to-webp"
	@echo "  make png-to-webp"
	@echo "  make mp4-to-smaller"
	@echo "  make all"

all: jpg-to-webp png-to-webp mp4-to-smaller

clean:
	rm *.webp *.mp4

jpg-to-webp:
	@for file in originals/*.jpg originals/*.jpeg; do \
		[ -f "$$file" ] || continue; \
		output="$$(basename "$${file%.*}").webp"; \
		[ -f "$$output" ] && { echo "Skipping $$output (exists)"; continue; }; \
		echo "Converting $$file -> $$output"; \
		convert "$$file" \
			-auto-orient \
			-resize '1200x>' \
			-quality 80 \
			-define webp:method=6 \
			-strip \
			"$$output" || exit 1; \
	done


png-to-webp:
	@for file in originals/*.png; do \
		[ -f "$$file" ] || continue; \
		output="$$(basename "$${file%.*}").webp"; \
		[ -f "$$output" ] && { echo "Skipping $$output (exists)"; continue; }; \
		echo "Converting $$file -> $$output"; \
		convert "$$file" \
			-auto-orient \
			-resize '1200x>' \
			-quality 80 \
			-define webp:method=6 \
			-strip \
			"$$output" || exit 1; \
	done
	

mp4-to-smaller:
	@for file in originals/*.mp4; do \
		[ -f "$$file" ] || continue; \
		output="$$(basename "$${file%.mp4}")-smaller.mp4"; \
		[ -f "$$output" ] && { echo "Skipping $$output (exists)"; continue; }; \
		echo "Converting $$file -> $$output"; \
		ffmpeg -i "$$file" \
			-vf "fps=30,scale=960:-2" \
			-c:v libx264 \
			-preset slow \
			-crf 30 \
			-pix_fmt yuv420p \
			-an \
			-movflags +faststart \
			"$$output" || exit 1; \
	done
