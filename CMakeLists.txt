idf_build_get_property(idf_ver_major IDF_VERSION_MAJOR)
idf_build_get_property(idf_ver_minor IDF_VERSION_MINOR)

# esp_driver_gpio was introduced in v5.3; earlier versions use the monolithic 'driver' component
if((idf_ver_major GREATER 5) OR (idf_ver_major EQUAL 5 AND idf_ver_minor GREATER_EQUAL 3))
    set(gpio_req esp_driver_gpio)
else()
    set(gpio_req driver)
endif()

idf_component_register(
    SRCS 
        "src/esp_bus.c"
        "src/esp_bus_msg.c"
        "src/esp_bus_svc.c"
        "src/esp_bus_btn.c"
        "src/esp_bus_led.c"
    INCLUDE_DIRS 
        "include"
    PRIV_INCLUDE_DIRS
        "src"
    REQUIRES 
        freertos
        ${gpio_req}
        esp_timer
)
