# Magic tends to be magic
A big problem related to parented entities is the fact they become "invisible" to traces. Intentionally or not, this could lead to parented entities to become practically unkillable, along with the fact the player becomes incapable of directly interacting with the entity.

This led to people starting to use Wire Gates as a parent receiving prop, as they were capable of retaining interactions on the entities that were parented to them, but nobody really knew why exactly gates. Later on, it was discovered it was actually some of the models on Wiremod that had this property. The reason why a handful of these models are capable of doing that is unknown and still a topic of discussion among the Wiremod team and regulars.

We decided to find all the models that were capable of doing this. Any server with `acf_gamemode` set to a non-zero value will enforce the use of these models on parented ACF entities. If a player decides to parent any ACF entity, the receiving prop will need to use one of these models, otherwise the entity will get disabled.

# The list
Here's the list of all the models you can use to parent ACF entities.
* `models/blacknecro/ledboard60.mdl`
* `models/blacknecro/tv_plasma_4_3.mdl`
* `models/bull/buttons/key_switch.mdl`
* `models/bull/buttons/rocker_switch.mdl`
* `models/bull/buttons/toggle_switch.mdl`
* `models/bull/gates/capacitor.mdl`
* `models/bull/gates/capacitor_mini.mdl`
* `models/bull/gates/capacitor_nano.mdl`
* `models/bull/gates/logic.mdl`
* `models/bull/gates/logic_mini.mdl`
* `models/bull/gates/logic_nano.mdl`
* `models/bull/gates/microcontroller1.mdl`
* `models/bull/gates/microcontroller1_mini.mdl`
* `models/bull/gates/microcontroller1_nano.mdl`
* `models/bull/gates/microcontroller2.mdl`
* `models/bull/gates/microcontroller2_mini.mdl`
* `models/bull/gates/microcontroller2_nano.mdl`
* `models/bull/gates/processor.mdl`
* `models/bull/gates/processor_mini.mdl`
* `models/bull/gates/processor_nano.mdl`
* `models/bull/gates/resistor.mdl`
* `models/bull/gates/resistor_mini.mdl`
* `models/bull/gates/resistor_nano.mdl`
* `models/bull/gates/transistor1.mdl`
* `models/bull/gates/transistor1_mini.mdl`
* `models/bull/gates/transistor1_nano.mdl`
* `models/bull/gates/transistor2.mdl`
* `models/bull/gates/transistor2_mini.mdl`
* `models/bull/gates/transistor2_nano.mdl`
* `models/bull/various/gyroscope.mdl`
* `models/bull/various/speaker.mdl`
* `models/bull/various/subwoofer.mdl`
* `models/bull/various/usb_socket.mdl`
* `models/bull/various/usb_stick.mdl`
* `models/cheeze/buttons/button_0.mdl`
* `models/cheeze/buttons/button_1.mdl`
* `models/cheeze/buttons/button_2.mdl`
* `models/cheeze/buttons/button_3.mdl`
* `models/cheeze/buttons/button_4.mdl`
* `models/cheeze/buttons/button_5.mdl`
* `models/cheeze/buttons/button_6.mdl`
* `models/cheeze/buttons/button_7.mdl`
* `models/cheeze/buttons/button_8.mdl`
* `models/cheeze/buttons/button_9.mdl`
* `models/cheeze/buttons/button_arm.mdl`
* `models/cheeze/buttons/button_clear.mdl`
* `models/cheeze/buttons/button_enter.mdl`
* `models/cheeze/buttons/button_fire.mdl`
* `models/cheeze/buttons/button_minus.mdl`
* `models/cheeze/buttons/button_muffin.mdl`
* `models/cheeze/buttons/button_plus.mdl`
* `models/cheeze/buttons/button_reset.mdl`
* `models/cheeze/buttons/button_set.mdl`
* `models/cheeze/buttons/button_start.mdl`
* `models/cheeze/buttons/button_stop.mdl`
* `models/cheeze/pcb/pcb0.mdl`
* `models/cheeze/pcb/pcb1.mdl`
* `models/cheeze/pcb/pcb2.mdl`
* `models/cheeze/pcb/pcb3.mdl`
* `models/cheeze/pcb/pcb4.mdl`
* `models/cheeze/pcb/pcb5.mdl`
* `models/cheeze/pcb/pcb6.mdl`
* `models/cheeze/pcb/pcb7.mdl`
* `models/cheeze/pcb/pcb8.mdl`
* `models/cheeze/wires/amd_test.mdl`
* `models/cheeze/wires/cpu.mdl`
* `models/cheeze/wires/cpu2.mdl`
* `models/cheeze/wires/gyroscope.mdl`
* `models/cheeze/wires/mini_chip.mdl`
* `models/cheeze/wires/mini_cpu.mdl`
* `models/cheeze/wires/mini_cpu2.mdl`
* `models/cheeze/wires/nano_chip.mdl`
* `models/cheeze/wires/nano_compare.mdl`
* `models/cheeze/wires/nano_cpu.mdl`
* `models/cheeze/wires/nano_logic.mdl`
* `models/cheeze/wires/nano_math.mdl`
* `models/cheeze/wires/nano_memory.mdl`
* `models/cheeze/wires/nano_select.mdl`
* `models/cheeze/wires/nano_timer.mdl`
* `models/cheeze/wires/nano_trig.mdl`
* `models/cheeze/wires/nano_value.mdl`
* `models/cheeze/wires/ram.mdl`
* `models/cheeze/wires/router.mdl`
* `models/cheeze/wires/speaker.mdl`
* `models/cheeze/wires/wireless_card.mdl`
* `models/cyborgmatt/capacitor_large.mdl`
* `models/cyborgmatt/capacitor_medium.mdl`
* `models/cyborgmatt/capacitor_small.mdl`
* `models/expression 2/cpu_controller.mdl`
* `models/expression 2/cpu_controller_mini.mdl`
* `models/expression 2/cpu_controller_nano.mdl`
* `models/expression 2/cpu_expression.mdl`
* `models/expression 2/cpu_expression_mini.mdl`
* `models/expression 2/cpu_expression_nano.mdl`
* `models/expression 2/cpu_interface.mdl`
* `models/expression 2/cpu_interface_mini.mdl`
* `models/expression 2/cpu_interface_nano.mdl`
* `models/expression 2/cpu_microchip.mdl`
* `models/expression 2/cpu_microchip_mini.mdl`
* `models/expression 2/cpu_microchip_nano.mdl`
* `models/expression 2/cpu_processor.mdl`
* `models/expression 2/cpu_processor_mini.mdl`
* `models/expression 2/cpu_processor_nano.mdl`
* `models/hammy/pci_card.mdl`
* `models/hammy/pci_slot.mdl`
* `models/holograms/cone.mdl`
* `models/holograms/cube.mdl`
* `models/holograms/cylinder.mdl`
* `models/holograms/hexagon.mdl`
* `models/holograms/hq_cone.mdl`
* `models/holograms/hq_cubinder.mdl`
* `models/holograms/hq_cylinder.mdl`
* `models/holograms/hq_dome.mdl`
* `models/holograms/hq_hdome.mdl`
* `models/holograms/hq_hdome_thick.mdl`
* `models/holograms/hq_hdome_thin.mdl`
* `models/holograms/hq_icosphere.mdl`
* `models/holograms/hq_rcube.mdl`
* `models/holograms/hq_rcube_thick.mdl`
* `models/holograms/hq_rcube_thin.mdl`
* `models/holograms/hq_rcylinder.mdl`
* `models/holograms/hq_rcylinder_thick.mdl`
* `models/holograms/hq_rcylinder_thin.mdl`
* `models/holograms/hq_sphere.mdl`
* `models/holograms/hq_stube.mdl`
* `models/holograms/hq_stube_thick.mdl`
* `models/holograms/hq_stube_thin.mdl`
* `models/holograms/hq_torus.mdl`
* `models/holograms/hq_torus_oldsize.mdl`
* `models/holograms/hq_torus_thick.mdl`
* `models/holograms/hq_torus_thin.mdl`
* `models/holograms/hq_tube.mdl`
* `models/holograms/hq_tube_thick.mdl`
* `models/holograms/hq_tube_thin.mdl`
* `models/holograms/icosphere.mdl`
* `models/holograms/icosphere2.mdl`
* `models/holograms/icosphere3.mdl`
* `models/holograms/octagon.mdl`
* `models/holograms/plane.mdl`
* `models/holograms/prism.mdl`
* `models/holograms/pyramid.mdl`
* `models/holograms/sphere.mdl`
* `models/holograms/sphere2.mdl`
* `models/holograms/sphere3.mdl`
* `models/holograms/tetra.mdl`
* `models/holograms/torus.mdl`
* `models/holograms/torus2.mdl`
* `models/holograms/torus3.mdl`
* `models/jaanus/thruster_flat.mdl`
* `models/jaanus/wiretool/wiretool_beamcaster.mdl`
* `models/jaanus/wiretool/wiretool_controlchip.mdl`
* `models/jaanus/wiretool/wiretool_detonator.mdl`
* `models/jaanus/wiretool/wiretool_gate.mdl`
* `models/jaanus/wiretool/wiretool_grabber_forcer.mdl`
* `models/jaanus/wiretool/wiretool_input.mdl`
* `models/jaanus/wiretool/wiretool_output.mdl`
* `models/jaanus/wiretool/wiretool_pixel_lrg.mdl`
* `models/jaanus/wiretool/wiretool_pixel_med.mdl`
* `models/jaanus/wiretool/wiretool_pixel_sml.mdl`
* `models/jaanus/wiretool/wiretool_range.mdl`
* `models/jaanus/wiretool/wiretool_siren.mdl`
* `models/jaanus/wiretool/wiretool_speed.mdl`
* `models/jaanus/wiretool/wiretool_waypoint.mdl`
* `models/killa-x/speakers/speaker_medium.mdl`
* `models/killa-x/speakers/speaker_small.mdl`
* `models/kobilica/capacatitor.mdl`
* `models/kobilica/lowpolygate.mdl`
* `models/kobilica/relay.mdl`
* `models/kobilica/transistor.mdl`
* `models/kobilica/transistorsmall.mdl`
* `models/kobilica/value.mdl`
* `models/kobilica/wiremonitorbig.mdl`
* `models/kobilica/wiremonitorrt.mdl`
* `models/kobilica/wiremonitorrtbig.mdl`
* `models/kobilica/wiremonitorsmall.mdl`
* `models/led.mdl`
* `models/led2.mdl`
* `models/segment.mdl`
* `models/segment2.mdl`
* `models/segment3.mdl`
* `models/wingf0x/altisasocket.mdl`
* `models/wingf0x/ethernetplug.mdl`
* `models/wingf0x/ethernetsocket.mdl`
* `models/wingf0x/hdmiplug.mdl`
* `models/wingf0x/hdmisocket.mdl`
* `models/wingf0x/isaplug.mdl`
* `models/wingf0x/isasocket.mdl`
* `models/wingf0x/altisasocket.mdl`
* `models/wingf0x/ethernetplug.mdl`
* `models/wingf0x/ethernetplug.mdl`
* `models/wingf0x/ethernetsocket.mdl`
* `models/wingf0x/ethernetsocket.mdl`
* `models/wingf0x/hdmiplug.mdl`
* `models/wingf0x/hdmiplug.mdl`
* `models/wingf0x/hdmisocket.mdl`
* `models/wingf0x/hdmisocket.mdl`
* `models/wingf0x/isaplug.mdl`
* `models/wingf0x/isaplug.mdl`
* `models/wingf0x/isasocket.mdl`
* `models/wingf0x/isasocket.mdl`