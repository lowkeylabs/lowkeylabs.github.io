
stop:
	@echo Conversion helpers

jpeg-to-png:
	mogrify \
	-format webp \
	-auto-orient \
	-resize '1200x>' \
	-quality 80 \
	-define webp:method=6 \
	-strip \
	*.jpg


.PHONY: mp4-to-smaller

mp4-to-smaller:
	@for file in *.mp4; do \
		[ -f "$$file" ] || continue; \
		case "$$file" in *-smaller.mp4) continue ;; esac; \
		output="$${file%.mp4}-smaller.mp4"; \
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
