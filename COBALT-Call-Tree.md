
```
open_boundary_register_restarts() 
     allocate and register OBC%tres_x, OBC%tres_y


MOM_initialize_state() 
    call fill_temp_salt_segments()      <---- initialize Tr(1&2)%t and Tr(1&2)%tres 
         Tr(m)%t(IsdB)= tv%T(IsdB)
         Tr(m)%tres=Tr(m)%t 
    call setup_OBC_tracer_reservoirs()
         OBC%tres_x(IsdB)=Tr(m)%t(IsdB) 

    **call restore_state()**                   <---- restart all tracers and  OBC%tres_x, OBC%tres_y

    if (.not. OBC%needs_IO_for_data)   call update_OBC_segment_data         

rotate_OBC_init()      
    call rotate_OBC_segment_data()
    call fill_temp_salt_segments()           <---- re-initialize!
         Tr(m)%t(IsdB)= tv%T(IsdB)
         Tr(m)%tres=Tr(m)%t 
         !!call setup_OBC_tracer_reservoirs()   <--- Not called anymore 
             !!OBC%tres_x(IsdB)=Tr(m)%t(IsdB)           <------ overwrites the restart    
    call open_boundary_init() 
          call pass_vector(OBC%tres_x,OBC%tres_y)

tracer_flow_control_init
   initialize_MOM_generic_tracer
      either Z-initialize call MOM_initialize_tracer_from_Z(tr_ptr)
      or           restart   call MOM_read_data(CS%IC_file, trim(g_tracer_name), tr_ptr, G%Domain)
      call fill_obgc_segments(tr_ptr)
           segment%tr_Reg%Tr(nt)%t = tr_ptr
           segment%tr_Reg%Tr(nt)%tres(:,:,:) = segment%tr_Reg%Tr(nt)%t(:,:,:)

loop:
step_MOM_dynamics() 
            call update_OBC_data()
                    call update_OBC_segment_data
                         if(first time call) Tr(m)%tres = Tr(m)%t
            call radiation_open_bdry_conds() 
                  Tr(m)%tres(IsdB) = OBC%tres_x(IsdB)
                  Tr(m)%tres(JsdB) = OBC%tres_y(JsdB)
step_MOM_tracer_dyn()
           call update_segment_tracer_reservoirs() 
               Tr(m)%tres(IsdB) = (1.0/fac1)*(Tr(m)%tres(IsdB) +u_L_out*Tr(m)%t(IsdB) - u_L_in*Tr(m)%t(IsdB))) !original, not repro
               Tr(m)%tres(IsdB) = (1.0/fac1)*(Tr(m)%tres(IsdB) +u_L_out*Tr(m)%t(IsdB) - u_L_in*Tr(m)%tres(IsdB))) !mod1, repro
               Tr(m)%tres(IsdB) = (1.0/fac1)*(Tr(m)%tres(IsdB) +u_L_out*Tr(m)%t(IsdB) - u_L_in*OBC%tres_x(IsdB))) !mod2, repro
               OBC%tres_x(IsdB)= Tr(m)%tres(IsdB)
               OBC%tres_y(JsdB)= Tr(m)%tres(JsdB)

coupler call update_ocean_model 
     call MOM_generic_tracer_fluxes_accumulate
     call step_MOM
          call step_MOM_dyn_
          call advect_tracer
          call tracer_hordiff
          call diabatic
               call tracer_vertdiff(T&S)
               call call_tracer_column_fns
                    call MOM_generic_tracer_column_physics
                         call generic_tracer_source
                              call generic_COBALT_update_from_source
          call adiabatic
```