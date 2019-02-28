update scripts

TRUNCATE public.cancer_type, public.machine_type RESTART IDENTITY;
ALTER table cancer_type add cancer_type_short_name VARCHAR(20) NOT NULL;
ALTER table cancer_type add status tp_status default 'active';
ALTER table machine_type add status tp_status default 'active';

then run data.sql from github

//manualy add enum types (Malignant and Benign) on tp_pathology_status 👍
//ALTER TYPE tp_pathology_status ADD VALUE 'Malignant' AFTER 'malignant';
//ALTER TYPE tp_pathology_status ADD VALUE 'Benign' AFTER 'benign';

UPDATE roi_image SET pathology = 'Malignant' WHERE pathology = 'malignant';
UPDATE roi_image SET pathology = 'Benign' WHERE pathology = 'benign';

ALTER TYPE tp_pathology_status RENAME TO tp_pathology_status_old;
CREATE TYPE tp_pathology_status AS ENUM('Malignant', 'Benign');

DROP VIEW IF EXISTS public.v_roi_image cascade;

ALTER TABLE roi_image ALTER COLUMN pathology TYPE tp_pathology_status USING pathology::text::tp_pathology_status;
DROP TYPE tp_pathology_status_old;

then run view.sql from github