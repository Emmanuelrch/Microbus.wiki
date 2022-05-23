````
Para esta demo se ocupo la base de datos postgresql,
al momento que el contenedor de docker se ejecuta postgres crea una database automaticamente.
A continuacion se ejecutaran los siguientes script para crear las tablas de la base de datos.

create table alcaldia
(
    id     serial
        constraint alcaldia_pk
            primary key,
    nombre text,
    status boolean
);

alter table alcaldia
    owner to postgres;

create table diccionario_datos
(
    id_tabla                   integer default nextval('dicionario_datos_id_seq'::regclass) not null
        constraint diccionario_datos_pk
            primary key,
    date_updated               timestamp,
    vehicle_id                 integer,
    vehicle_label              numeric,
    position_latitude          numeric,
    position_longitude         numeric,
    geographic_point           text,
    position_speed             numeric,
    position_odometer          numeric,
    trip_schedule_relationship numeric,
    trip_id                    numeric,
    trip_start_date            bigint,
    trip_route_id              integer,
    vehicle_current_status     numeric,
    id                         integer,
    alcaldiaid                 integer
        constraint diccionario_datos_alcaldia_id_fk
            references alcaldia
);

alter table diccionario_datos
    owner to postgres;

y eso es todo para crear las tablas que se estan utilizado.