# Makefile for the focaltech touchscreen drivers.



obj-$(CONFIG_TOUCHSCREEN_FTS_SPI) += focaltech_spi.o
focaltech_spi-y := focaltech_core.o \
		focaltech_ex_fun.o \
		focaltech_ex_mode.o \
		focaltech_gesture.o \
		focaltech_esdcheck.o \
		focaltech_point_report_check.o \
		focaltech_proximity.o


focaltech_spi-y += focaltech_flash_spi.o


focaltech_spi-y += focaltech_spi_v2.o


focaltech_spi-y += focaltech_debug.o

focaltech_spi-y += focaltech_hp.o



focaltech_spi-y += focaltech_test/focaltech_test.o
focaltech_spi-y += focaltech_test/focaltech_test_ini.o
focaltech_spi-y += focaltech_test/supported_ic/focaltech_test_ft8057m.o